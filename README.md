# bilibili-online

[![License: MITNC-1.1](https://img.shields.io/badge/License-MITNC--1.1-red.svg)](https://github.com/the-shop/mitnc/blob/v1.1/LICENSE)

B站热门视频在线人数实时监控与 Banner 抓取展示。

## 致谢

本项目参考了以下优秀的开源项目和网站：

- [bilibili-banner](https://github.com/palxiao/bilibili-banner): B站首页 Banner 抓取与展示。
- [bilibili-online-ranking](https://github.com/nbt0/bilibili-online-ranking): B站在线人数排行榜。
- [online.xn--10v.link](https://online.xn--10v.link/): 当前在线页面站点。

## 功能

- **Web 展示**: 展示实时在线人数排名和动态 Banner。
- **Banner 缓存**: 页面优先从浏览器本地缓存恢复上次 Banner，再通过 `apps/web/assets/latest.json` 校验是否有新素材，减少刷新闪烁。
- **数据采集 (Worker)**: 定时抓取 B站热门视频的在线人数。
- **Banner 抓取 (Grabber)**: 每日定时抓取 B站首页动态 Banner。

## Docker 部署 (推荐)

本项目支持 Docker 部署，且支持 ARM (Apple Silicon) 和 x86 架构。

### 前置要求

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### Tags

| Tag | Architecture | Description |
| :--- | :--- | :--- |
| `latest` | Multi-Arch (`amd64` + `arm64`) | 默认推荐。会根据宿主机架构自动拉取对应镜像。 |
| `arm64` | ARM64 | 显式锁定 ARM64（Apple Silicon / Raspberry Pi）时使用。 |

> 说明：从现在开始，`latest` 已包含 `linux/amd64` 与 `linux/arm64` 两个架构。
> 一般无需手动区分，直接使用 `latest` 即可。

### 镜像发布（维护者）

如需重新发布镜像，建议使用以下命令：

```bash
# 1) 发布独立 ARM64 镜像（可选，但建议保留）
docker --context default buildx build \
  --builder default \
  --platform linux/arm64 \
  -t mikukko/bilibili-online:arm64 \
  --push .

# 2) 让 latest 成为 amd64 + arm64 多架构清单
docker buildx imagetools create \
  -t mikukko/bilibili-online:latest \
  mikukko/bilibili-online@sha256:<amd64-manifest-digest> \
  mikukko/bilibili-online@sha256:<arm64-manifest-digest>
```

发布后可用以下命令检查：

```bash
docker buildx imagetools inspect mikukko/bilibili-online:latest
docker buildx imagetools inspect mikukko/bilibili-online:arm64
```

### 快速启动

1. 下载 docker-compose.yml 文件
   ```bash
   # 你可以直接复制本项目中的 docker-compose.yml
   ```

2. 启动服务：
   ```bash
   docker-compose up -d
   ```

2. 访问页面：
   打开浏览器访问 [http://localhost:3000](http://localhost:3000)

3. 查看日志：
   ```bash
   # 查看所有服务日志
   docker-compose logs -f

   # 查看特定服务日志
   docker-compose logs -f worker
   docker-compose logs -f grabber
   ```

### 服务说明

- **web**: 前端页面服务，运行在 3000 端口。
- **grabber**: 每天早上 6:00 (可配置) 自动抓取 B站 Banner。
- **worker**: 每 10 分钟 (可配置) 更新一次视频在线人数数据。

### 配置

你可以复制 `.env.example` 为 `.env` 来修改配置，或者直接修改 `docker-compose.yml` 中的环境变量：

- `GRAB_HOUR`: Banner 抓取时间 (小时，0-23)。
- `UPDATE_INTERVAL_SEC`: Worker 更新间隔 (秒)。
- `MAX_CONCURRENCY`: Worker 并发请求数。
- `TZ`: 时区 (默认为 Asia/Shanghai)。

## 本地开发

### 安装依赖

**Web & Grabber**:
```bash
cd apps/web
npm install
```

**Worker**:
```bash
cd apps/worker
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 运行

**Web**:
```bash
cd apps/web
npm run dev
```

**Grabber**:
```bash
cd apps/web
node src/grab.js           # 单次运行
node src/grab.js --schedule # 定时模式
```

**Worker**:
```bash
cd apps/worker
python worker.py
```

## 许可

本项目的原创代码采用 [MITNC-1.1](LICENSE) 许可。第三方代码及素材遵循各自的许可。
