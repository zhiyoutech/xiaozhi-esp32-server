# 本地编译docker镜像方法

现在本项目已经使用github自动编译docker功能，本文档是提供给有本地编译docker镜像需求的朋友准备的。

1、安装docker
```
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```
2、编译docker镜像
```
#进入项目根目录
# 编译server-base
docker build -t ghcr.io/zhiyoutech/xiaozhi-esp32-server:server-base -f ./Dockerfile-server-base .
# 编译server
docker build -t xiaozhi-esp32-server:server_latest -f ./Dockerfile-server .
# 编译web
docker build -t xiaozhi-esp32-server:web_latest -f ./Dockerfile-web .

# 编译完成后，可以使用docker-compose启动项目
# docker-compose.yml你需要修改成自己编译的镜像版本。
cd main/xiaozhi-server
docker compose up -d
```

3、上传镜像到github
```
# docker tag xiaozhi-esp32-server:server-base ghcr.io/zhiyoutech/xiaozhi-esp32-server:server-base
# docker tag xiaozhi-esp32-server:web_latest ghcr.io/zhiyoutech/xiaozhi-esp32-server:web_latest
# docker tag xiaozhi-esp32-server:server_latest ghcr.io/zhiyoutech/xiaozhi-esp32-server:server_latest
# docker push ghcr.io/zhiyoutech/xiaozhi-esp32-server:server-base
# docker push ghcr.io/zhiyoutech/xiaozhi-esp32-server:web_latest
# docker push ghcr.io/zhiyoutech/xiaozhi-esp32-server:server_latest

4、彻底清空编译缓存
```
docker builder prune -af