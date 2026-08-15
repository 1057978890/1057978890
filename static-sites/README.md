# 静态网页 Docker 托管（配合 Sun-Panel）

Sun-Panel 添加卡片时只能填 `http://` 或 `https://` 地址。本机用浏览器打开 `file:///C:/.../waveform.html` 能看，但这个协议进不了导航页，也不能给别人用。

解决办法：在 VPS 上用一个静态文件服务器，把目录映射成网站。这样每个小工具都有一个正常网址，直接填进 Sun-Panel。

## 最快用法（官方 Nginx）

这就是最成熟、最简单的方案：**官方 `nginx:alpine` 镜像**。把静态文件放进 `/opt/static-sites/html`，再用 Compose 启动：

```bash
mkdir -p /opt/static-sites/html/waveform
# 把你的波形页（index.html 和 css/js）拷进上面这个目录
```

```yaml
services:
  static-sites:
    image: nginx:alpine
    container_name: static-sites
    restart: unless-stopped
    ports:
      - "8088:80"
    volumes:
      - /opt/static-sites/html:/usr/share/nginx/html:ro
```

保存为 `docker-compose.yml` 后执行：

```bash
docker compose up -d
```

浏览器打开：

```text
http://你的VPS公网IP:8088/
```

能打开就说明已经是 HTTP 服务了，可以加到 Sun-Panel。

## 推荐：一个端口托管全部小工具

不要每个网页单独开一个容器。一个 Nginx 就够了，**一个子目录 = 一个工具 = 一个网址**。

```text
html/
  index.html          →  http://IP:8088/
  waveform/           →  http://IP:8088/waveform/
    index.html
    app.js            （如果有）
  另一个工具/         →  http://IP:8088/另一个工具/
    index.html
```

单文件也可以，直接丢进去：

```text
html/waveform.html    →  http://IP:8088/waveform.html
```

改文件立刻生效，不用重启容器（只读挂载的是目录，文件内容会同步）。新增、删除目录也不用重启。

本目录里的 `docker-compose.yml` 就是上面这一份。拷到 VPS 后：

```bash
mkdir -p /opt/static-sites/html/waveform
# 把波形页拷进 /opt/static-sites/html/waveform/
docker compose -f docker-compose.yml up -d
```

默认端口 `8088`。要改端口，只改 `"8088:80"` 的左边。网页目录不是 `./html` 的话，改 `volumes` 里冒号左边的路径。

## 加到 Sun-Panel

在 Sun-Panel 里新增卡片：

| 项目 | 填写示例 |
| --- | --- |
| 标题 | 波形绘制 |
| 地址 | `http://你的VPS:8088/waveform/` |
| 图标 | 随意 |

如果 Sun-Panel 和这个静态站在同一台机器：

- 你自己在外网访问：填公网 IP 或域名
- 只在家里/内网用：可以填内网 IP，例如 `http://192.168.1.10:8088/waveform/`
- Sun-Panel 有「内外网模式」时，可以把内外网地址都填上

路径末尾建议带 `/`，例如 `/waveform/`，这样相对路径的 css/js 不会找错。

## 已经有域名 / HTTPS 时

如果 Sun-Panel 是 `https://nav.example.com`，静态页还用 `http://IP:8088` 会有两个麻烦：

1. 浏览器可能提示「不安全」
2. Sun-Panel 的「网页小窗口」(iframe) 经常打不开 HTTP 页面

更好的做法是走同一套反向代理，例如 Caddy / Nginx Proxy Manager / 宝塔：

```text
https://nav.example.com          →  sun-panel:3002
https://nav.example.com/apps/    →  static-sites:80
```

或单独子域名：

```text
https://apps.example.com/waveform/  →  static-sites
```

然后 Sun-Panel 卡片填 `https://apps.example.com/waveform/`。

本仓库的 Nginx 已允许 iframe 嵌入（没有设置 `X-Frame-Options`），方便 Sun-Panel 小窗口打开。

## 其它可选镜像

| 方案 | 适合谁 | 说明 |
| --- | --- | --- |
| **nginx:alpine**（本仓库） | 几乎所有人 | 官方镜像，文档最多，最稳 |
| [static-web-server](https://github.com/static-web-server/static-web-server) | 想更少配置 | 专门跑静态站，环境变量就能开目录列表 |
| [caddy:alpine](https://hub.docker.com/_/caddy) | 需要自动 HTTPS | 自带证书，适合直接暴露 80/443 |
| httpd:alpine | 习惯 Apache 的人 | 同样挂载 `htdocs` 即可 |

`static-web-server` 的等价一行命令：

```bash
docker run -d --name static-sites --restart unless-stopped \
  -p 8088:80 \
  -e SERVER_DIRECTORY_LISTING=true \
  -v /opt/static-sites/html:/public:ro \
  joseluisq/static-web-server:2-alpine
```

一般没有必要，官方 Nginx 已经够用。

## 安全提醒

这个容器默认是**把目录公开成网站**。波形页、计算器这类纯前端工具通常没问题；不要把含密码、密钥、私人笔记的文件放进 `html/`。

如果只想自己用，可以：

- 防火墙只放行家里 IP
- 或在反向代理上加 HTTP Basic Auth / SSO
- 或不要把 `8088` 映射到公网，只让 Nginx/Caddy 在 Docker 内网反代
