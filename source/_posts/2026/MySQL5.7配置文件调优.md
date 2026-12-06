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

按服务器配置情况，为MySQL分配的内存最多4G，使用多核X86_64处理器，SSD硬盘。且项目服务器架设在内网，没有高并发、没有大量数据库读写请求、可以容忍一定程度的短时间数据丢失。我对比了Qwen和DeepSeek给出的生产级MySQL5.7配置，以及MySQL5.7官方镜像的默认配置，得出以下个人认为最优配置。

- my.cnf

```ini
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

执行以下命令进行构建并导出压缩包。

```bash
podman build --platform linux/amd64 -t localhost/mysql-5.7-amd64:$(date +%Y%m%d) ./

podman image save localhost/mysql-5.7-amd64:$(date +%Y%m%d) | zstd > mysql-5.7-amd64-$(date +%Y%m%d).tar.zst
sha1sum mysql-5.7-amd64-$(date +%Y%m%d).tar.zst | tee mysql-5.7-amd64-$(date +%Y%m%d).tar.zst.sha1
```
