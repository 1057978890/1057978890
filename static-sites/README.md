# 静态网页 Docker 托管（配合 Sun-Panel）

Sun-Panel 添加卡片时只能填 `http://` 或 `https://` 地址。本机用浏览器打开 `file:///C:/.../waveform.html` 能看，但这个协议进不了导航页，也不能给别人用。

解决办法：在 VPS 上用一个静态文件服务器，把目录映射成网站。这样每个小工具都有一个正常网址，直接填进 Sun-Panel。

## 最快用法（官方 Nginx）

这就是最成熟、最简单的方案：**官方 `nginx:alpine` 镜像**。网页目录和 Compose 文件放在同一层：

```yaml
services:
  static-sites:
    image: nginx:alpine
    container_name: static-sites
    restart: unless-stopped
    ports:
      - "8088:80"
    volumes:
      - ./static-sites:/usr/share/nginx/html:ro
      - ./nginx.conf:/etc/nginx/conf.d/default.conf:ro
```

把 `nginx.conf` 和 `docker-compose.yml` 放在同一层，网页放在旁边的 `static-sites/waveform/index.html`，然后：

```bash
docker compose up -d
```

浏览器打开（注意是 **http** 和 **8088**）：

```text
http://你的VPS公网IP:8088/waveform/
```

能打开就说明已经是 HTTP 服务了，可以加到 Sun-Panel。

## 访问 403 / 打不开时

官方 Nginx 默认**不允许列目录**。根目录没有 `index.html` 时，访问 `/` 就会在日志里出现：

```text
directory index of "/usr/share/nginx/html/" is forbidden
HEAD / HTTP/1.0" 403
```

这不代表容器没起来。按下面核对：

1. **端口是 8088，不是 8080。** `ports` 里 `"8088:80"` 的左边才是浏览器端口。
2. **用 http，不要用 https。** 日志里的 `\x16\x03\x01... 400` 是 TLS 握手打到了明文 HTTP 端口。地址栏写成 `https://IP:8088`，或反代把后端协议设成 HTTPS，都会这样。
3. **波形页的地址是子路径。** 目录是 `static-sites/waveform/index.html` 时，应访问 `http://IP:8088/waveform/`，不是 `http://IP:8088/`。
4. 把本目录的 `nginx.conf` 挂进容器后，访问 `/` 会显示目录列表，不再 403。改完 Compose 需要 `docker compose up -d --force-recreate`。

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

本仓库示例网页在 `html/`。你现在的 VPS 若是下面这种结构：

```text
/root/docker/nginx/
  docker-compose.yml
  nginx.conf
  static-sites/
    waveform/
      index.html
```

`volumes` 应写成 `./static-sites:/usr/share/nginx/html:ro`。默认端口 `8088`，要改只改 `"8088:80"` 的左边。

## 加到 Sun-Panel

在 Sun-Panel 里新增卡片：

| 项目 | 填写示例 |
| --- | --- |
| 标题 | 波形分析 |
| 地址 | `http://你的VPS:8088/waveform/` |
| 图标 | 上传 `waveform/icon.png`，或填 `http://你的VPS:8088/waveform/icon.png` |

如果 Sun-Panel 和这个静态站在同一台机器：

- 你自己在外网访问：填公网 IP 或域名
- 只在家里/内网用：可以填内网 IP，例如 `http://192.168.1.10:8088/waveform/`
- Sun-Panel 有「内外网模式」时，可以把内外网地址都填上

路径末尾建议带 `/`，例如 `/waveform/`，这样相对路径的 css/js 不会找错。

## 浏览器标签页小图标（favicon）

浏览器标签上的图标，和 Sun-Panel 卡片图标是两回事，要分别设置。

每个页面在 `<head>` 里加上这三行（路径按该页面自己的目录）：

```html
<link rel="icon" href="./favicon.svg" type="image/svg+xml">
<link rel="icon" href="./favicon-32.png" type="image/png" sizes="32x32">
<link rel="apple-touch-icon" href="./apple-touch-icon.png">
```

对应文件：

| 页面 | 目录 | 标签图标 | Sun-Panel 用大图 |
| --- | --- | --- | --- |
| 静态小工具 | 网站根目录 | `favicon.svg` / `favicon-32.png` | `icon.png` |
| 波形分析 | `waveform/` | 同上，放在 `waveform/` 里 | `waveform/icon.png` |

换上你自己的波形 `index.html` 时，**不要删掉**这些图标文件，只要把上面三行 `<link>` 拷进你网页的 `<head>`。

Sun-Panel 卡片不会自动读取网页 favicon，需要在添加卡片时手动上传 `icon.png`，或把图片网址填进去。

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
