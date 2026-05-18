# Coturn

当前这套资料对应线上 `PairDrop` 使用的独立 `coturn` 服务。

## 当前设计

- 部署方式：Debian 原生安装 `coturn`
- 对外地址：`<from-sops:server.host>`
- 认证方式：静态用户名密码
- 当前启用明文 `STUN/TURN`
- 当前不启用 `TURNS`

## 云防火墙

- `3478/tcp`
- `3478/udp`
- `49160-49200/udp`

## 当前账号

- 用户名：`<from-sops:turn.username>`
- 密码：`<from-sops:turn.credential>`

## 线上关键文件

- `/etc/turnserver.conf`
- `/etc/default/coturn`

## 安装

```bash
sudo apt-get update
sudo apt-get install -y coturn
```

## 配置下发

```bash
sudo install -m 644 turnserver.conf /etc/turnserver.conf
sudo install -m 644 default-coturn /etc/default/coturn
sudo systemctl restart coturn
```

## 查看状态

```bash
sudo systemctl status coturn
sudo ss -lntup | rg '3478|49160|49200'
sudo journalctl -u coturn -n 100 --no-pager
```

## 和 PairDrop 的关系

`PairDrop` 使用本目录上一层的 `rtc_config.json` 接入这套 `coturn`。

当前使用：

- `stun:<from-sops:server.host>:3478`
- `turn:<from-sops:server.host>:3478?transport=udp`
- `turn:<from-sops:server.host>:3478?transport=tcp`

## 说明

- 当前机器是云主机内网地址 `10.0.16.14` 加公网 `<from-sops:server.host>`
- `external-ip=<from-sops:server.host>/10.0.16.14` 是关键项
- 后续如果要补 `TURNS`，再追加域名和证书
