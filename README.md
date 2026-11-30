# FOSSBilling for TerraMaster TOS

FOSSBilling  是面向 TerraMaster TOS 的应用说明与部署文档。

## 应用简介

FOSSBilling 是一个可在自有 NAS 上运行的容器应用。

- 上游项目：https://fossbilling.org/
- Docker 镜像：fossbilling/fossbilling:0.8.9
- 项目仓库：https://github.com/waskevin/tnas-app-fossbilling

## 双架构支持

本项目按双架构准备，目标平台为：

- linux/amd64（x86_64）
- linux/arm64（aarch64）

镜像版本固定为 0.8.9，不使用 latest。发布前应分别在 amd64 与 arm64 节点完成镜像拉取和启动检查。

## Docker Compose 运行示例

```bash
docker compose up -d
```

官方 Compose 部署同时运行 FOSSBilling 和 MariaDB；应用容器监听 80，TOS 映射为 10169。首次访问后，在安装向导中使用数据库主机 `mariadb`、数据库 `fossbilling`、用户 `fossbilling` 和配置的密码完成初始化。

## 配置与数据

- Compose named volume `fossbilling_data` 持久化应用配置、上传文件、主题和扩展。
- Compose named volume `mariadb_data` 持久化数据库；`MARIADB_PASSWORD` 可通过环境变量覆盖。
- 不在仓库、镜像或 compose 文件中写入密码、令牌和私钥。
- 数据卷使用持久化目录，卸载时按用户选择保留或删除。

## 合规与维护

- 来源：上游项目和 Docker Hub 镜像。
- 版本：固定版本标签，变更时更新说明。
- 权限：默认不使用 privileged 和 host network。
- 许可证：以 FOSSBilling 上游项目许可证为准。

## 相关链接

- 上游：https://fossbilling.org/
- 镜像：https://hub.docker.com/r/fossbilling/fossbilling


## 仓库文件

- README.md：项目说明与双架构部署说明。
- pp-metadata.json：镜像、版本和架构元数据。
- docker-compose.yml：基础容器启动示例。

## 仓库文件说明

`README.md` 为用户说明，`docker-compose.yml` 为部署配置，`app-metadata.json` 为应用元数据；其余文件按应用实际目录提供。
