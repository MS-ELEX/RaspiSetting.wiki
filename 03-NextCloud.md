# NextCloudの設定

## 1.nginx
```
sudo apt install nginx
```
## 2.nextcloud
```
sudo snap install nextcloud
sudo snap set nextcloud ports.http=3001
```
### 2.1 ログインID　を設定する
ID  :  adminuser  
pass： adminpassword
```
sudo nextcloud.manual-install adminuser adminpassword
```
### 2.2 信頼するドメインを設定
```
sudo nextcloud.occ config:system:set trusted_domains 1 --value=xxx.example.com
```
### 2.3 設定
```
sudo nextcloud.occ config:system:set overwritehost --value="xxx.example.com"
sudo nextcloud.occ config:system:set overwriteprotocol --value="http"
sudo nextcloud.occ config:system:set overwritewebroot --value="/nextcloud"
sudo nextcloud.occ config:system:set overwrite.cli.url --value="https://xxx.example.com/nextcloud"
```
### 2.4 設定を確認する
```
sudo nextcloud.occ config:list
```

### 3 nginx の設定
```
sudo nano /etc/nginx/conf.d/xxx.example.com.conf
```

```
  server {
    listen 443 ssl; # managed by Certbot
    server_name  *.example.com;
    
    // 省略

  location / {
    // Webアプリ用の設定
  }

  // Nextcloud用　ここを追記
  location ^~ /nextcloud/ {
    rewrite ^/nextcloud(.*) $1 break;
    proxy_pass http://localhost:81;
  }
```