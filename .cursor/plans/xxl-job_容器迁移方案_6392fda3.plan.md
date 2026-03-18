---
name: XXL-JOB Admin 容器迁移方案
overview: 将 XXL-JOB Admin 从 Kubernetes 集群迁移到 Ubuntu 服务器的 /data/xxljob 目录，使用 Docker 容器化部署。包括从 K8s 导出数据库、构建镜像并推送到阿里云容器镜像服务。
todos:
  - id: get-mysql-info
    content: 从 K8s ConfigMap 获取 MySQL 连接信息
    status: completed
  - id: export-k8s-data
    content: 从阿里云 RDS MySQL 导出数据库备份到本地
    status: pending
  - id: build-push-image
    content: 构建 xxl-job-admin 镜像并推送到阿里云
    status: pending
  - id: prepare-server
    content: 在目标服务器准备 /data/xxljob 目录结构
    status: pending
  - id: deploy-mysql
    content: 部署 MySQL 8.4 容器并导入数据
    status: pending
  - id: deploy-admin
    content: 部署 xxl-job-admin 容器并验证功能
    status: pending
  - id: test-verify
    content: 测试任务调度功能，验证迁移成功
    status: pending
  - id: setup-backup
    content: 配置数据库定时备份
    status: pending
isProject: false
---

# XXL-JOB 容器化迁移方案

## 一、数据库选型评估

### MySQL vs PostgreSQL

**结论：必须使用 MySQL**

根据代码分析，XXL-JOB 目前**仅支持 MySQL**，不支持 PostgreSQL：

1. **依赖配置**（[pom.xml](pom.xml)）
  - 使用 MySQL Connector J：`mysql-connector-j` 版本 9.5.0
  - MyBatis 持久层配置与 MySQL 绑定
2. **SQL 语法兼容性**（[tables_xxl_job.sql](doc/db/tables_xxl_job.sql)）
  - 使用 MySQL 特定的 `AUTO_INCREMENT`
  - 字符集配置：`CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci`
  - 使用 MySQL 特定的引擎：`ENGINE = InnoDB`
3. **代码层面**（[application.properties](xxl-job-admin/src/main/resources/application.properties)）
  - JDBC URL：`jdbc:mysql://...`
  - Driver：`com.mysql.cj.jdbc.Driver`

### MySQL 版本推荐

**推荐版本：MySQL 8.4**

根据项目配置分析：

1. **项目使用的 MySQL 版本要求**
  - 最低版本：MySQL 5.7+（支持 utf8mb4）
  - 推荐版本：MySQL 8.0+ 
  - Docker Compose 配置使用：**MySQL 8.4**（[docker-compose.yml](docker-compose.yml) 第 6 行）
  - MySQL Connector J 9.5.0 完全支持 MySQL 8.x
2. **版本选择理由**
  - MySQL 8.4 是当前稳定版本
  - 与项目的 MySQL Connector J 9.5.0 完全兼容
  - 支持项目所需的所有特性（utf8mb4、InnoDB、事务等）
  - 性能和安全性优于 5.7
3. **数据库特性要求**
  - 字符集：utf8mb4
  - 存储引擎：InnoDB
  - 事务支持：必须
  - 连接池：HikariCP（默认最大 30 个连接）

---

## 二、当前环境配置信息

### K8s 环境信息（已获取）

**集群信息**：

- 集群名称：asi-ali-hk-dc-bigdata-ack-test01
- 命名空间：data-xxljob-test
- Deployment：xxl-job-admin-32
- 镜像：registry.akusre.com/data/xxl-job-admin:3.2.0

**MySQL 数据库信息**（从 ConfigMap xxljob32 获取）：

- 类型：阿里云 RDS MySQL
- 地址：rm-3ns30o7cqg8l5hpoi.mysql.rds.aliyuncs.com:3306
- 数据库名：xxljob32
- 用户名：xxljob32
- 密码：123xxlJOB78910

**Java 版本**（从 Dockerfile 确认）：

- 基础镜像：openjdk:21-jdk-slim
- Java 版本：OpenJDK 21
- 编译版本：Java 17（源代码编译需要）

### 目标架构

**Ubuntu Server + Docker**：

```
/data/xxljob/
├── docker-compose.yml
├── mysql/
│   ├── data/           # MySQL 数据目录
│   ├── logs/           # MySQL 日志
│   └── conf/           # MySQL 配置
├── logs/               # xxl-job-admin 日志
└── backup/             # 数据库备份目录
```

**容器组件**：

- MySQL 8.4 容器（数据持久化）
- xxl-job-admin 容器（OpenJDK 21）
- Docker Network：xxl-job-network

### 部署方案

#### 方案一：使用现有 Docker Compose（推荐）

直接使用项目的 [docker-compose.yml](docker-compose.yml)，该文件已配置好三个服务：

- MySQL 8.4
- xxl-job-admin
- xxl-job-executor-sample-springboot

**优点**：

- 开箱即用，配置完整
- 包含健康检查和依赖管理
- 自动构建镜像或使用 Docker Hub 镜像
- 网络自动配置

**需要调整的配置**：

1. MySQL 数据持久化路径（第 19-21 行）
2. 端口映射（如有冲突）
3. 数据库密码（推荐修改默认密码）

#### 方案二：仅部署 xxl-job-admin（轻量级）

如果已有独立的 MySQL 服务器，只需部署 xxl-job-admin 容器。

---

## 三、迁移步骤

### 步骤 1：从阿里云 RDS MySQL 导出数据

在当前服务器（可以访问 RDS 的服务器）执行：

```bash
# 导出数据库（使用从 ConfigMap 获取的连接信息）
mysqldump -h rm-3ns30o7cqg8l5hpoi.mysql.rds.aliyuncs.com \
  -P 3306 \
  -u xxljob32 \
  -p'123xxlJOB78910' \
  --single-transaction \
  --routines \
  --triggers \
  xxljob32 > xxljob32_backup_$(date +%Y%m%d_%H%M%S).sql

# 验证导出文件
ls -lh xxljob32_backup_*.sql
```

### 步骤 2：编译项目并构建镜像

在当前服务器执行：

```bash
# 1. 激活 Java 17 环境（编译需要）
cd /data/github/xxl-job
source .jdk17

# 2. 编译打包
mvn clean package -DskipTests

# 3. 构建 xxl-job-admin 镜像
cd xxl-job-admin
docker build -t xxl-job-admin:3.4.0 .

# 4. 标记镜像
docker tag xxl-job-admin:3.4.0 \
  crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0

# 5. 推送到阿里云镜像仓库
docker push crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0
```

**注意**：

- 如果需要登录阿里云镜像仓库：

```bash
  docker login --username=你的用户名 crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com
  

```

### 步骤 3：准备目标服务器

在目标 Ubuntu 服务器上执行：

```bash
# 1. 创建目录结构
sudo mkdir -p /data/xxljob/{mysql/{data,logs,conf},logs,backup}
sudo chown -R $(id -u):$(id -g) /data/xxljob

# 2. 将数据库备份文件传输到目标服务器
# 在源服务器执行：
scp xxljob32_backup_*.sql 目标服务器:/data/xxljob/backup/

# 3. 将 docker-compose.yml 复制到目标服务器
scp /data/github/xxl-job/docker-compose.yml 目标服务器:/data/xxljob/
```

### 步骤 4：修改 Docker Compose 配置

在目标服务器上创建 `/data/xxljob/docker-compose.yml`：

```yaml
# docker-compose version
version: '3.8'

services:
  mysql:
    image: mysql:8.4
    container_name: xxl-job-mysql
    environment:
      MYSQL_ROOT_PASSWORD: 你的安全密码
      MYSQL_DATABASE: xxl_job
    ports:
      - "3306:3306"
    volumes:
      - /data/xxljob/mysql/conf:/etc/mysql/conf.d
      - /data/xxljob/mysql/logs:/var/log/mysql
      - /data/xxljob/mysql/data:/var/lib/mysql
    command: >-
      --character-set-server=utf8mb4
      --collation-server=utf8mb4_unicode_ci
      --max_connections=500
      --innodb_buffer_pool_size=1G
    healthcheck:
      test: ["CMD", "mysqladmin", "ping", "-h", "localhost"]
      timeout: 20s
      retries: 10
    networks:
      - xxl-job-network
    restart: unless-stopped

  xxl-job-admin:
    image: crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0
    container_name: xxl-job-admin
    environment:
      # JVM 参数（Java 21）
      JAVA_OPTS: "-Xms512m -Xmx1024m -XX:+UseG1GC -Duser.timezone=GMT+08"
      # 日志目录
      LOG_HOME: "/data/applogs"
      # 应用参数
      PARAMS: >-
        --server.port=8080
        --spring.datasource.url=jdbc:mysql://mysql:3306/xxl_job?useUnicode=true&characterEncoding=UTF-8&autoReconnect=true&serverTimezone=Asia/Shanghai
        --spring.datasource.username=root
        --spring.datasource.password=你的安全密码
        --spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver
        --xxl.job.accessToken=default_token
        --xxl.job.i18n=zh_CN
    ports:
      - "8080:8080"
    volumes:
      - /data/xxljob/logs:/data/applogs
    depends_on:
      mysql:
        condition: service_healthy
    networks:
      - xxl-job-network
    restart: unless-stopped

networks:
  xxl-job-network:
    driver: bridge
```

**重要配置说明**：

- MySQL 数据持久化到 `/data/xxljob/mysql/data`
- 日志输出到 `/data/xxljob/logs`
- 时区设置为 GMT+08
- Java 21 运行环境
- 使用 G1GC 垃圾回收器

### 步骤 5：部署并导入数据

在目标服务器执行：

```bash
cd /data/xxljob

# 1. 先启动 MySQL 容器
docker-compose up -d mysql

# 2. 等待 MySQL 健康检查通过
docker-compose exec mysql mysqladmin ping -h localhost

# 3. 导入数据库备份
docker-compose exec -T mysql mysql -uroot -p你的安全密码 xxl_job < backup/xxljob32_backup_*.sql

# 4. 验证数据导入
docker-compose exec mysql mysql -uroot -p你的安全密码 -e "USE xxl_job; SHOW TABLES;"

# 5. 启动 xxl-job-admin
docker-compose up -d xxl-job-admin

# 6. 查看启动日志
docker-compose logs -f xxl-job-admin
```

### 步骤 6：验证部署

```bash
# 1. 检查容器状态
docker-compose ps

# 2. 检查健康状态
curl http://localhost:8080/xxl-job-admin/

# 3. 浏览器访问
# http://目标服务器IP:8080/xxl-job-admin/
# 默认账号：admin / 密码：123456

# 4. 验证数据库连接
docker-compose logs xxl-job-admin | grep -i "datasource\|mysql"
```

### 步骤 7：执行器迁移（后续）

执行器迁移由用户另外考虑，但需要注意：

1. **更新执行器配置**
  - 修改 `xxl.job.admin.addresses` 指向新的调度中心
  - 示例：`http://新服务器IP:8080/xxl-job-admin`
2. **在调度中心更新执行器组**
  - 登录调度中心 Web 界面
  - 进入"执行器管理"
  - 更新执行器地址列表

---

## 四、完整部署命令总结

### 在当前服务器执行（源端）

```bash
# 1. 导出数据库
cd /data/github/xxl-job
mysqldump -h rm-3ns30o7cqg8l5hpoi.mysql.rds.aliyuncs.com \
  -P 3306 -u xxljob32 -p'123xxlJOB78910' \
  --single-transaction --routines --triggers \
  xxljob32 > xxljob32_backup_$(date +%Y%m%d).sql

# 2. 编译打包
source .jdk17
mvn clean package -DskipTests

# 3. 构建并推送镜像
cd xxl-job-admin
docker build -t xxl-job-admin:3.4.0 .
docker tag xxl-job-admin:3.4.0 \
  crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0
docker push crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0
```

### 在目标服务器执行（目标端）

```bash
# 1. 创建目录
sudo mkdir -p /data/xxljob/{mysql/{data,logs,conf},logs,backup}
sudo chown -R $(id -u):$(id -g) /data/xxljob

# 2. 接收数据库备份文件（从源端传输）

# 3. 创建 docker-compose.yml（参考步骤 4 的配置）

# 4. 登录阿里云镜像仓库（如需要）
docker login --username=你的用户名 \
  crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com

# 5. 启动 MySQL
cd /data/xxljob
docker-compose up -d mysql

# 6. 导入数据
docker-compose exec -T mysql mysql -uroot -p你的密码 xxl_job \
  < backup/xxljob32_backup_*.sql

# 7. 启动 xxl-job-admin
docker-compose up -d xxl-job-admin

# 8. 查看日志
docker-compose logs -f
```

## 五、配置优化建议

### 5.1 生产环境优化

**MySQL 性能调优**：

```bash
# 根据服务器内存调整 innodb_buffer_pool_size
# 建议设置为可用内存的 50-70%
--innodb_buffer_pool_size=2G  # 8GB 内存服务器建议值
```

**JVM 参数调优**（Java 21）：

```yaml
JAVA_OPTS: >-
  -Xms1g -Xmx2g
  -XX:+UseG1GC
  -XX:MaxGCPauseMillis=200
  -XX:+HeapDumpOnOutOfMemoryError
  -XX:HeapDumpPath=/data/applogs/heapdump.hprof
```

### 5.2 安全配置

**必须修改的密码**：

1. MySQL root 密码（默认 root_pwd）
2. xxl-job 管理员密码（登录后立即修改）
3. accessToken（建议使用复杂字符串）

**网络安全**：

```bash
# 仅允许本地访问 MySQL（修改 docker-compose.yml）
ports:
  - "127.0.0.1:3306:3306"  # 不暴露到外网

# 配置防火墙
sudo ufw allow 8080/tcp  # xxl-job-admin
sudo ufw enable
```

**数据备份**：

```bash
# 创建备份脚本 /data/xxljob/backup_script.sh
#!/bin/bash
BACKUP_DIR="/data/xxljob/backup"
DATE=$(date +%Y%m%d_%H%M%S)
docker exec xxl-job-mysql mysqldump -uroot -p你的密码 xxl_job | \
  gzip > ${BACKUP_DIR}/xxl_job_${DATE}.sql.gz

# 保留最近 30 天的备份
find ${BACKUP_DIR} -name "xxl_job_*.sql.gz" -mtime +30 -delete

# 添加到 crontab
# 每天凌晨 2 点备份
# 0 2 * * * /data/xxljob/backup_script.sh >> /data/xxljob/backup.log 2>&1
```

---

## 六、资源要求

### 软件版本要求


| 组件             | 版本         | 说明                 |
| -------------- | ---------- | ------------------ |
| Docker         | 20.10+     | 容器运行环境             |
| Docker Compose | 2.0+       | 容器编排工具             |
| MySQL          | 8.4        | 数据库（容器）            |
| Java（运行时）      | OpenJDK 21 | xxl-job-admin 容器内置 |
| Java（编译）       | JDK 17     | 源码编译需要             |


### 服务器配置要求

**最小配置**（测试环境）：

- CPU：2 核
- 内存：4 GB
- 磁盘：20 GB（SSD 推荐）
- 网络：100 Mbps

**推荐配置**（生产环境）：

- CPU：4 核+
- 内存：8 GB+
- 磁盘：50 GB+ SSD
- 网络：1 Gbps
- 备份存储：独立磁盘或网络存储

---

## 七、回滚方案

如果迁移失败，可以快速回滚：

### 方案 1：保持 K8s 环境不变

迁移期间**不要删除 K8s 中的部署**，确保可以快速切换回去：

```bash
# 停止目标服务器的容器
cd /data/xxljob
docker-compose down

# K8s 环境保持运行，无需操作
# 执行器连接配置切换回 K8s 调度中心地址
```

### 方案 2：使用数据库备份恢复

如果数据库出现问题：

```bash
# 停止服务
docker-compose down

# 清理数据目录
rm -rf /data/xxljob/mysql/data/*

# 重新启动 MySQL
docker-compose up -d mysql

# 重新导入备份
docker-compose exec -T mysql mysql -uroot -p密码 xxl_job < backup/xxljob32_backup_*.sql
```

---

## 八、重要注意事项

### 8.1 迁移前准备

- 确认业务低峰期进行迁移
- 提前通知相关人员
- 准备回滚方案
- 导出最新的数据库备份
- 记录当前 K8s 配置信息

### 8.2 数据库注意事项

**字符集和排序规则**：

- 必须使用 utf8mb4 字符集
- 排序规则：utf8mb4_unicode_ci
- 确保源库和目标库一致

**数据完整性验证**：

```bash
# 导出后验证表数量
docker-compose exec mysql mysql -uroot -p密码 -e \
  "SELECT COUNT(*) FROM information_schema.tables WHERE table_schema='xxl_job';"

# 应该有 8 张表
```

### 8.3 时区配置

**关键时区设置**：

1. 容器时区：GMT+08（通过 JAVA_OPTS 设置）
2. MySQL 时区：Asia/Shanghai（在 JDBC URL 中设置）
3. 确保 Cron 表达式按预期执行

**验证时区**：

```bash
# 检查容器时区
docker exec xxl-job-admin date
docker exec xxl-job-mysql date

# 检查 MySQL 时区
docker exec xxl-job-mysql mysql -uroot -p密码 -e "SELECT @@global.time_zone, @@session.time_zone;"
```

### 8.4 网络连通性

**端口检查**：

- 8080：xxl-job-admin Web 端口
- 3306：MySQL 端口（建议不对外暴露）
- 确保执行器能够访问 8080 端口

**防火墙配置**：

```bash
# 检查端口监听
sudo netstat -tlnp | grep -E '8080|3306'

# 测试端口可达性
curl http://localhost:8080/xxl-job-admin/
```

### 8.5 日志监控

**关键日志位置**：

- xxl-job-admin 日志：`/data/xxljob/logs`
- MySQL 日志：`/data/xxljob/mysql/logs`
- Docker 容器日志：`docker-compose logs`

**监控命令**：

```bash
# 实时查看日志
docker-compose logs -f --tail=100

# 查看错误日志
docker-compose logs | grep -i error

# 检查调度日志表
docker exec xxl-job-mysql mysql -uroot -p密码 -e \
  "SELECT COUNT(*) FROM xxl_job.xxl_job_log WHERE DATE(trigger_time) = CURDATE();"
```

### 8.6 性能监控

**容器资源监控**：

```bash
# 查看容器资源使用
docker stats xxl-job-admin xxl-job-mysql

# 查看 MySQL 连接数
docker exec xxl-job-mysql mysql -uroot -p密码 -e "SHOW STATUS LIKE 'Threads_connected';"
```

### 8.7 迁移预计时间


| 阶段     | 预计时间         | 说明        |
| ------ | ------------ | --------- |
| 数据库导出  | 5-10 分钟      | 取决于数据量    |
| 镜像构建   | 5-10 分钟      | 首次构建      |
| 镜像推送   | 5-10 分钟      | 取决于网络     |
| 数据库导入  | 5-10 分钟      | 取决于数据量    |
| 服务启动验证 | 5 分钟         | 容器启动和健康检查 |
| **总计** | **30-50 分钟** | 不含准备工作    |


**调度中断时间**：约 10-15 分钟（从停止 K8s 到新环境验证通过）

---

## 九、快速参考卡片

### 关键配置信息

**源环境（K8s）**：

```
数据库：rm-3ns30o7cqg8l5hpoi.mysql.rds.aliyuncs.com:3306
数据库名：xxljob32
用户名：xxljob32
镜像：registry.akusre.com/data/xxl-job-admin:3.2.0
```

**目标环境（Ubuntu）**：

```
部署路径：/data/xxljob
镜像仓库：crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com/snowwind/xxljob:3.4.0
访问地址：http://目标IP:8080/xxl-job-admin/
默认账号：admin / 123456
```

### 常用命令

```bash
# 查看容器状态
docker-compose ps

# 查看日志
docker-compose logs -f

# 重启服务
docker-compose restart xxl-job-admin

# 进入容器
docker exec -it xxl-job-admin bash
docker exec -it xxl-job-mysql mysql -uroot -p

# 停止服务
docker-compose down

# 启动服务
docker-compose up -d
```

### 故障排查


| 问题         | 检查命令                                                                      | 解决方案          |
| ---------- | ------------------------------------------------------------------------- | ------------- |
| 无法访问 Web   | `docker-compose logs xxl-job-admin`                                       | 检查容器日志，确认端口映射 |
| 数据库连接失败    | `docker-compose logs xxl-job-admin | grep -i mysql`                       | 检查数据库密码和连接串   |
| 镜像拉取失败     | `docker login crpi-vcu1znkb7wch9bz8.cn-shenzhen.personal.cr.aliyuncs.com` | 登录镜像仓库        |
| MySQL 无法启动 | `docker-compose logs mysql`                                               | 检查数据目录权限      |


---

## 十、相关文件

- **部署配置**：[docker-compose.yml](docker-compose.yml)（需根据方案修改）
- **数据库脚本**：[tables_xxl_job.sql](doc/db/tables_xxl_job.sql)
- **应用配置示例**：[application.properties](xxl-job-admin/src/main/resources/application.properties)
- **Dockerfile**：[xxl-job-admin/Dockerfile](xxl-job-admin/Dockerfile)（使用 OpenJDK 21）
- **K8s 环境文档**：[kubernetes.md](doc/dev/kubernetes.md)
- **K8s ConfigMap**：xxljob32（包含数据库连接信息）

---

## 十一、后续优化建议

1. **监控告警**
  - 集成 Prometheus + Grafana 监控
  - 配置邮件/钉钉告警通知
  - 监控任务执行成功率
2. **高可用部署**
  - xxl-job-admin 集群部署（多副本）
  - MySQL 主从复制或 MGR 集群
  - 使用负载均衡器（Nginx/HAProxy）
3. **性能优化**
  - 根据任务量调整线程池配置
  - 优化 MySQL 索引和查询
  - 定期清理历史日志数据
4. **安全加固**
  - 启用 HTTPS 访问
  - 实施 IP 白名单
  - 定期更新容器镜像

---

**文档版本**：2.0  
**最后更新**：2026-01-08  
**适用版本**：XXL-JOB 3.4.0  
**维护者**：XXL-JOB 运维团队