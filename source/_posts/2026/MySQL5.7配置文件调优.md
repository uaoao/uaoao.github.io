---
title: MySQL5.7配置文件调优
date: 2026-12-7
tags:
  - 年份-2026
  - 阶段-自由
  - 文体-配置教程
  - 篇幅-中长篇
  - 主题-MySQL5.7
---

工作需要用容器化MySQL，便通过官方镜像构建自定义镜像，内容其实就只是增加了一个 `my.cnf` 配置文件。

## MySQL5.7 官方镜像

按服务器配置情况，为MySQL分配的内存最多4G，使用多核X86_64处理器，SSD硬盘。且项目服务器架设在内网，没有高并发、没有大量数据库读写请求、可以容忍一定程度的短时间数据丢失。我对比了Qwen和DeepSeek给出的生产级MySQL5.7配置，以及MySQL5.7官方镜像的默认配置，得出以下个人认为最优配置。

- my.cnf

```ini
# /etc/mysql/my.cnf
#
# author:   uaoao <uaoao@github.io>
# create:   2026-12-2
# update:   2026-12-8
# description:  MySQL5.7 optimized configuration. Suggest free memory: 4GB
#

[client]
default-character-set = utf8mb4

[mysqld]
# Basic settings
character-set-server = utf8mb4
collation-server = utf8mb4_general_ci

# Basic connections and performance
skip_name_resolve = 1
max_connections = 1000
max_connect_errors = 10000
table_open_cache = 2048
back_log = 600

# Timeout settings
wait_timeout = 1200
interactive_timeout = 1200

# InnoDB core settings
innodb_buffer_pool_size = 2G
innodb_buffer_pool_instances = 2
innodb_flush_log_at_trx_commit = 2
innodb_log_file_size = 1G
innodb_log_buffer_size = 64M
innodb_flush_method = O_DIRECT
innodb_io_capacity = 2000
innodb_io_capacity_max = 4000

# Memory and buffer
sort_buffer_size = 2M
join_buffer_size = 2M
read_buffer_size = 2M
read_rnd_buffer_size = 2M
tmp_table_size = 128M
max_heap_table_size = 128M

# Other
thread_cache_size = 96
max_allowed_packet = 64M
lower_case_table_names = 1
explicit_defaults_for_timestamp = 1
sql_mode = STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION

[mysql]
default-character-set = utf8mb4

```

MySQL5.7 可以在交互式终端执行 `SHOW VARIABLES LIKE 'open_files_limit';` 查询默认值。镜像构建内容如下。

- Containerfile

```txt
FROM docker.1ms.run/library/mysql:5.7
COPY my.cnf /etc/mysql/my.cnf

```

- podman-build-amd64.sh

```bash
#!/usr/bin/bash

set -e

BUILD_PLATFORM=amd64
BUILD_NAME=mysql5.7
BUILD_DATE=$(/usr/bin/date +%Y%m%d)

/usr/bin/podman build --platform linux/$BUILD_PLATFORM -t localhost/${BUILD_NAME}-${BUILD_PLATFORM}:${BUILD_DATE} ./
/usr/bin/podman image save localhost/${BUILD_NAME}-${BUILD_PLATFORM}:${BUILD_DATE} | /usr/bin/gzip >${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz
/usr/bin/sha1sum ${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz | /usr/bin/tee ${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz.sha1

echo '[INFO] build finish'

```

## MySQL5.7 Bitnami 镜像

由于工作中用了ARM服务器，MySQL5.7没有官方的 aarch64 架构镜像，故改用 Bitnami/MySQL5.7 镜像。

- my.cnf

```ini
# /opt/bitnami/mysql/conf/my.cnf
#
# author:   uaoao <uaoao@github.io>
# create:   2026-12-2
# update:   2026-12-10
# description:  Bitnami/MySQL5.7 optimized configuration. Suggest free memory: 4GB
#

[mysqladmin]
user=

[client]
default-character-set=utf8mb4
port=3306
socket=/opt/bitnami/mysql/tmp/mysql.sock
plugin_dir=/opt/bitnami/mysql/lib/plugin

[manager]
port=3306
socket=/opt/bitnami/mysql/tmp/mysql.sock
pid_file=/opt/bitnami/mysql/tmp/mysqld.pid

[mysqld]
# Basic settings
character-set-server=utf8mb4
collation-server=utf8mb4_general_ci
basedir=/opt/bitnami/mysql
port=3306
tmpdir=/opt/bitnami/mysql/tmp
socket=/opt/bitnami/mysql/tmp/mysql.sock
pid_file=/opt/bitnami/mysql/tmp/mysqld.pid
bind_address=0.0.0.0
log_error=/opt/bitnami/mysql/logs/mysqld.log
plugin_dir=/opt/bitnami/mysql/lib/plugin
datadir=/bitnami/mysql/data
slow_query_log=0
long_query_time=10.0
lower_case_table_names=1
explicit_defaults_for_timestamp=1
sql_mode=STRICT_TRANS_TABLES,NO_ZERO_IN_DATE,NO_ZERO_DATE,ERROR_FOR_DIVISION_BY_ZERO,NO_ENGINE_SUBSTITUTION

# Basic connections and performance
skip_name_resolve=1
max_connections=1000
max_connect_errors=10000
table_open_cache=2048
back_log=600

# Timeout settings
wait_timeout=1200
interactive_timeout=1200

# InnoDB core settings
innodb_buffer_pool_size=2G
innodb_buffer_pool_instances=2
innodb_flush_log_at_trx_commit=2
innodb_log_file_size=1G
innodb_log_buffer_size=64M
innodb_flush_method=O_DIRECT
innodb_io_capacity=2000
innodb_io_capacity_max=4000

# Memory and buffer
thread_cache_size=96
max_allowed_packet=64M
sort_buffer_size=2M
join_buffer_size=2M
read_buffer_size=2M
read_rnd_buffer_size=2M
tmp_table_size=128M
max_heap_table_size=128M

```

- Containerfile

```txt
FROM docker.1panel.live/bitnami/mysql:5.7

COPY my.cnf /opt/bitnami/mysql/conf/my.cnf
VOLUME ["/bitnami/mysql/data"]

```

- podman-build-amd64.sh

```bash
#!/usr/bin/bash

set -e

BUILD_PLATFORM=amd64
BUILD_NAME=bitnami_mysql5.7
BUILD_DATE=$(/usr/bin/date +%Y%m%d)

/usr/bin/podman build --platform linux/$BUILD_PLATFORM -t localhost/${BUILD_NAME}-${BUILD_PLATFORM}:${BUILD_DATE} ./
/usr/bin/podman image save localhost/${BUILD_NAME}-${BUILD_PLATFORM}:${BUILD_DATE} | /usr/bin/gzip >${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz
/usr/bin/sha1sum ${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz | /usr/bin/tee ${BUILD_NAME}-${BUILD_PLATFORM}-${BUILD_DATE}.tar.gz.sha1

echo '[INFO] build finish'

```