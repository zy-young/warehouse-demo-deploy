# CN收货仓库系统 Demo

这是一个纯静态前端 demo，入口文件为 `index.html`。

默认登录账号：

```text
用户名：admin
密码：admin
```

## 本地预览

```bash
python3 -m http.server 4173
```

浏览器打开：

```text
http://127.0.0.1:4173
```

## 推送到 GitHub

在当前目录执行：

```bash
git init
git add .
git commit -m "Initial warehouse system demo"
git branch -M main
git remote add origin git@github.com:你的用户名/warehouse-demo.git
git push -u origin main
```

如果你使用 HTTPS 地址，则把 remote 改成：

```bash
git remote add origin https://github.com/你的用户名/warehouse-demo.git
```

## 部署到阿里云 ECS

以下以 Ubuntu 服务器为例。

### 1. 安装 Nginx 和 Git

```bash
sudo apt update
sudo apt install -y nginx git
```

### 2. 拉取 GitHub 仓库

```bash
sudo mkdir -p /var/www/warehouse-demo
sudo chown -R $USER:$USER /var/www/warehouse-demo
git clone https://github.com/你的用户名/warehouse-demo.git /var/www/warehouse-demo
```

### 3. 配置 Nginx

复制本项目的 `nginx-warehouse-demo.conf` 到服务器：

```bash
sudo cp nginx-warehouse-demo.conf /etc/nginx/sites-available/warehouse-demo
sudo ln -s /etc/nginx/sites-available/warehouse-demo /etc/nginx/sites-enabled/warehouse-demo
sudo nginx -t
sudo systemctl reload nginx
```

如果服务器系统没有 `sites-available` / `sites-enabled` 目录，可以把配置内容放到：

```text
/etc/nginx/conf.d/warehouse-demo.conf
```

然后执行：

```bash
sudo nginx -t
sudo systemctl reload nginx
```

### 4. 阿里云安全组

在阿里云 ECS 安全组中放行：

```text
80/tcp
443/tcp
```

如果只是临时测试，也可以先用服务器公网 IP 访问：

```text
http://你的服务器公网IP
```

## 后续更新部署

本地修改后推送 GitHub：

```bash
git add .
git commit -m "Update demo"
git push
```

服务器更新：

```bash
cd /var/www/warehouse-demo
git pull
sudo systemctl reload nginx
```

## HTTPS

域名解析到阿里云服务器后，可以使用 Certbot 申请免费 HTTPS 证书：

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d 你的域名
```

