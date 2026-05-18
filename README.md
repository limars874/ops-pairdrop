# PairDrop

当前这套目录对应线上已经跑通的 `PairDrop + coturn` 配置。

## 目录

- `docker-compose.yml`
- `.env`
- `rtc_config.json`
- `coturn/README.md`
- `coturn/turnserver.conf`
- `coturn/default-coturn`

## 当前线上行为

- `PairDrop` 容器只跑应用本体
- 不直接暴露宿主机端口
- 通过 `gateway_network` 由 `pingap` 反代
- 域名是 `pair.t.yuntap.com`
- `rtc_config.json` 使用自建 `STUN/TURN`
- `coturn` 使用 Debian 原生安装

## PairDrop 启动

```bash
docker compose up -d
```

## PairDrop 查看状态

```bash
docker compose ps
docker compose logs --tail=200
```

## RTC 配置

`rtc_config.json` 当前线上内容包含：

- `stun:<from-sops:server.host>:3478`
- `turn:<from-sops:server.host>:3478?transport=udp`
- `turn:<from-sops:server.host>:3478?transport=tcp`

修改 `rtc_config.json` 后，需要重新创建容器：

```bash
docker compose up -d
```

## 和 Pingap 的配合

- `upstream` 指向 `pairdrop:3000`
- `pair-root` 必须开启 `enable_reverse_proxy_headers = true`
- 这项配置直接决定 `X-Forwarded-For` 是否传给 PairDrop
- 如果没传真实 IP，跨网络客户端会被错误塞进同一个 `ip room`

## 说明

- 当前镜像版本固定为 `ghcr.io/schlagmichdoch/pairdrop:v1.11.2`
- `PairDrop` 容器自身日志很少，问题排查主要看浏览器 console 和 `pingap` 日志
- `coturn` 的部署资料已经收进本目录 `coturn/`
