# SunnyTV Docker 0.1.12

适用于 Linux amd64 和 arm64。镜像托管在私有 GitHub Container Registry。公开的 Compose 文件不包含源码、账号或拉取凭据。

## 首次安装

你的 GitHub 账号需要获得 sunnytv-player 包的读取权限。准备带有 read:packages 权限的个人访问令牌（classic）。运行下面的登录命令，在 Password 提示时粘贴令牌。部署时请使用同一个系统用户。

```sh
mkdir -p sunnytv-web
cd sunnytv-web
curl -fsSL https://raw.githubusercontent.com/xudong7587/SunnyTV-releases/main/docker/compose.yaml -o compose.yaml
docker login ghcr.io -u YOUR_GITHUB_USERNAME
```

在当前目录创建 .env，填入自己设置的网页密码，至少 8 位。请妥善保管此文件。不要将 GitHub 令牌写到这里。

```dotenv
SUNNY_PASSWORD=
SUNNY_PORT=8090
```

```sh
chmod 600 .env
docker compose pull
docker compose up -d
docker compose ps
```

浏览器打开 http://NAS地址:8090 ，输入网页密码后添加媒体源。通过公网使用时，请在反向代理上配置 HTTPS。需要保留原数据时，沿用原来的 Compose 项目名和 sunnytv-data 卷。升级时替换 compose.yaml 后重新运行 pull 和 up -d，保留 .env 和已有的网络配置。不要执行 docker compose down -v。
