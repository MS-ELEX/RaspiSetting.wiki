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