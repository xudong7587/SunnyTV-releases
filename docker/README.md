# SunnyTV Docker 0.1.12

下载 [docker-compose.yaml](https://raw.githubusercontent.com/xudong7587/SunnyTV-releases/main/docker/docker-compose.yaml)，在文件所在目录用 Docker Compose 启动。

```sh
docker compose -f docker-compose.yaml up -d
docker compose -f docker-compose.yaml exec sunnytv cat /data/.web-password
```

打开 `http://NAS地址:8090`，用第二条命令显示的密码登录。
