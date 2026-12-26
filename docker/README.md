# SunnyTV Docker 版

下载 [docker-compose.ymal](https://raw.githubusercontent.com/xudong7587/SunnyTV-releases/main/docker/docker-compose.ymal)，在文件所在目录用 Docker Compose 启动。

```sh
docker compose -f docker-compose.ymal up -d
docker compose -f docker-compose.ymal exec sunnytv cat /data/.web-password
```

打开 `http://NAS地址:8090`，用第二条命令显示的密码登录。
