# Linux工具部署功能记录


<!--more-->
Linux服务器工具部署记录：用户管理、环境配置等常用操作。
<!--more-->

## 添加普通用户

```shell
useradd -m -G users,wheel,audio -s /bin/bash larry
passwd larry
Password: (Enter the password for larry)
Re-enter password: (Re-enter the password to verify)
```

## gentoo emerge

1. 更新sync
```shell
emerge-webrsync

emerge --sync
```

2. 更新软件包
```shell
emerge --ask --verbose --update --deep --newuse --getbinpkg @world
```

3. 安装软件包
```shell
emerge --ask --verbose --getbinpkg 软件包名
```

## 编译内核

1. 配置key

```shell
openssl req -new -nodes -utf8 -sha256 -x509 -outform PEM -out kernel_key.pem -keyout kernel_key.pem
```
修改make.conf,将路径添加到
```shell
USE="modules-sign"

# Optionally, when using custom signing keys.
MODULES_SIGN_KEY="/path/to/kernel_key.pem"
MODULES_SIGN_CERT="/path/to/kernel_key.pem" # Only required if the MODULES_SIGN_KEY does not also contain the certificate
MODULES_SIGN_HASH="sha512" # Defaults to sha512
```

```shell
zcat /proc/config.gz > /usr/src/linux

genkernel --menuconfig all
```

## 配置交换文件
```shell
# 创建交换文件
sudo fallocate -l 2G /swapfile

# 修改权限只允许ROOT使用
sudo chmod 600 /swapfile

# 创建swapfile
sudo mkswap /swapfile

# 开启swapfile
sudo swapon /swapfile

# 写入fstab
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
```

## 安装nginx

1. 安装nginx
```shell
sudo apt install nginx
sudo systemctl enbale nginx
sudo systemctl restart nginx
```

2. 将网页文件放到**/var/www/html**文件夹下面

3. 执行配置

## `jenkins`安装

### 安装jdk

```shell
sudo apt install default-jdk
```
### 安装jenkins

```shell
wget -q -O - https://pkg.jenkins.io/debian-stable/jenkins.io.key | sudo apt-key add -
sudo sh -c 'echo deb https://pkg.jenkins.io/debian-stable binary/ > /etc/apt/sources.list.d/jenkins.list'
sudo apt-get update
sudo apt-get install jenkins
```
## `docker`安装

### 安装依赖

```shell
sudo apt install \
    apt-transport-https \
    ca-certificates \
    curl \
    gnupg-agent \
    software-properties-common
```
### 安装公钥

```shell
curl -fsSL https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu/gpg | sudo apt-key add -
```

### 设置仓库
```shell
sudo add-apt-repository \
   "deb [arch=amd64] https://mirrors.ustc.edu.cn/docker-ce/linux/ubuntu/ \
  $(lsb_release -cs) \
  stable"
```

### 安装Docker

```shell
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io
```

### 添加root组

```shell
sudo usermod -aG docker `whoami`
```

### docker辅助工具
+ docker-compose
+ lazydocker

## 嵌入式开发工具链

### arm编译工具链

```shell
sudo apt install gcc-arm-linux-gnueabihf
sudo apt install gcc-arm-linux-gnueabi
sudo apt install gcc-arm-none-eabi
```

### 测试工具

```shell
sudo apt install qemu
sudo apt install qemu-system-arm
sudo apt install qemu-user-static
sudo apt install qemu-user
sudo apt install qemu-user-binfmt
```

### 打包工具
```shell
sudo apt install u-boot-tools
```

## 代码在线阅读工具`Opengrok`

+ 安装jdk
+ 安装tomcat
+ 安装opengrok
+ 配置opengrok

下载链接</br>
[下载tomcat8](https://tomcat.apache.org/download-80.cgi)</br>
[下载tomcat9](https://tomcat.apache.org/download-90.cgi)</br>
[下载tomcat10](https://tomcat.apache.org/download-10.cgi)</br>

解压到/opt文件夹下面

```shell
tar zxvf apache-tomcat-x.x.x.tar.gz
sudo mv apache-tomcat-x.x.x/ /opt/apache-tomcat-x.x.x
sudo ln -s /opt/apache-tomcat-x.x.x /opt/tomcat
/opt/tomcat/bin/startup.sh
```

输入ip:8080,可以得到tomcat的网页,说明服务器安装成功

安装opengrok[官方参考](https://github.com/oracle/opengrok/wiki/How-to-setup-OpenGrok)</br>
[opengrok下载链接](https://github.com/oracle/opengrok/releases),
找到最新的进行下载即可;

1. 创建工作空间

为了保证所有的空间整洁,我们可以包所有的东西全部放到'opengrok'目录下,那么

```shell
mkdir /opt/opengrok
mkdir /opt/opengrok/{src,data,dist,etc,log}
tar -C /opt/opengrok/dist --strip-components=1 -xzf opengrok-X.Y.Z.tar.gz
```

2. 拷贝日志配置

```shell
cp /opt/opengrok/dist/doc/logging.properties /opt/opengrok/etc
```

3. 拷贝源码文件

**将文件放到/opt/opengrok/src**

4. 安装管理工具(可选)

```shell
$ cd tools
$ python3 -m venv env
$ . ./env/bin/activate
$ pip install opengrok-tools.tar.gz
```

5. 部署web应用
> 拷贝应用目录`lib/source.war`到`tomcat/webapps`中,程序就会自动部署;
> 但是我们本次不进行如此处理,这种部署方式需要手动处理文件索引.

```shell
opengrok-deploy -c /opt/opengrok/etc/configuration.xml \
    /opt/opengrok/dist/lib/source.war /opt/apache-tomcat/webapps
```

6. 执行扫描
```shell
opengrok-indexer \
    -J=-Djava.util.logging.config.file=/opt/opengrok/etc/logging.properties \
    -a /opt/opengrok/dist/lib/opengrok.jar -- \
    -c /usr/local/bin/ctags \
    -s /opt/opengrok/src -d /opt/opengrok/data -H -P -S -G \
    -W /opt/opengrok/etc/configuration.xml -U http://localhost:8080/source
```

## HTTPS配置

1. 安装acme.sh工具

```shell
curl https://get.acme.sh | sh -s email=my@example.com
```

```shell
wget -O -  https://get.acme.sh | sh -s email=my@example.com
```

同时脚本会将环境变量写道bashrc中

2.设置默认CA

```shell
acme.sh --set-default-ca --server letsencrypt
```

3.生成证书

+ 直接签发

```shell
acme.sh --issue -d mydomain.com -d www.mydomain.com --webroot /home/wwwroot/mydomain.com/
```

+ 使用 Apache 模式

```shell
acme.sh --issue --apache -d example.com -d www.example.com -d cp.example.com
```

+ nginx

```shell
acme.sh --issue --nginx -d example.com -d www.example.com -d cp.example.com
```

+ 独立模式

```shell
acme.sh --issue --standalone -d example.com -d www.example.com -d cp.example.com
```

4.安装证书

```shell
acme.sh --install-cert -d example.com \
    --key-file       /path/to/keyfile/in/nginx/key.pem  \
    --fullchain-file /path/to/fullchain/nginx/cert.pem \
    --reloadcmd     "service nginx reload"
```

5. 更新证书
```shell
acme.sh --renew -d example.com --force
```

6. 配置nginx

```shell
server {
    listen       443 ssl http2;
    listen       [::]:443 ssl http2;
    server_name  mengdemao.com;
    root         /var/www/mengdemao.com;

    ssl_certificate "/etc/nginx/ssl/mengdemao.com/fullchain.cer";
    ssl_certificate_key "/etc/nginx/ssl/mengdemao.com/mengdemao.com.key";
    ssl_session_cache shared:SSL:1m;
    ssl_session_timeout  10m;
    ssl_ciphers HIGH:!aNULL:!MD5;
    ssl_prefer_server_ciphers on;

    # Load configuration files for the default server block.
    include /etc/nginx/default.d/*.conf;

    error_page 404 /404.html;
        location = /40x.html {
    }

    error_page 500 502 503 504 /50x.html;
        location = /50x.html {
    }
}
```

## nfs

### 安装

``` shell
sudo apt-get install nfs-kernel-server
```

### 设置导出
``` shell
/home/exports *(rw,nohide,insecure,no_subtree_check,async,no_root_squash)
```

### 开启服务
``` shell
sudo /etc/init.d/nfs-kernel-server restart
```

### 测试
``` shell
sudo mount -t nfs -o nolock,vers=3 127.0.0.1:/home/exports /mnt
ls /mnt
```

## hawkbit安装

1. 安装jdk25
```shell
sudo apt update
sudo apt install openjdk-25-jdk
```

```shell
$ 安装rabbitmq服务
sudo apt install rabbitmq-server

$ 查看启动情况
sudo systemctl status rabbitmq-server
```

MariaDB安装
```shell
sudo apt update
sudo apt install mariadb-server mariadb-client galera-4 -y

sudo systemctl start mariadb
sudo systemctl enable mariadb
sudo systemctl status mariadb  # 确认状态为 active (running)

sudo mysql_secure_installation
mariadb -u root -p
```


### ✅ MariaDB配置数据库

**第 1 步：登录 MariaDB**

```bash
sudo mysql -u root
```
（或者用你刚设置好的密码登录：`mysql -u root -p`）

**第 2 步：创建 `hawkbit` 数据库**

在 `MariaDB [(none)]>` 提示符下执行：

```sql
CREATE DATABASE hawkbit CHARACTER SET latin1 COLLATE latin1_bin;
```

> **为什么用 `latin1`**：这是 hawkBit 官方推荐的字符集配置，用于保证其内部表结构和排序行为一致。不要改成 `utf8mb4`，否则可能与 hawkBit 的预期不符。

**第 3 步：授权给 hawkBit 使用的账户**

如果你用的是之前创建的专用账户 `hawkbit_user`：
```sql
GRANT ALL PRIVILEGES ON hawkbit.* TO 'hawkbit_user'@'localhost';
FLUSH PRIVILEGES;
```

如果你暂时用的是 `root` 账户：
```sql
GRANT ALL PRIVILEGES ON hawkbit.* TO 'root'@'localhost';
FLUSH PRIVILEGES;
```

**第 4 步：确认数据库已创建**

```sql
SHOW DATABASES;
```
列表中应该能看到 `hawkbit`。然后 `EXIT;` 退出。

**第 5 步：重新启动 hawkBit**

用之前的启动命令重新运行即可。这次 Flyway 能连上 `hawkbit` 库，`ddl-auto=update` 会自动建表并写入默认的 `admin` 用户。

运行服务器
```shell
java -jar ./hawkbit-monolith/hawkbit-update-server/target/hawkbit-update-server-0-SNAPSHOT.jar
```


## microbin安装

### 🛠️ 第一步：获取 MicroBin 二进制文件

有两种主流方式可以获取到可执行文件，你可以按需选择。

**方式一：直接下载预编译版本（推荐，最简单）**

MicroBin 官方在 GitHub 上为不同平台提供了预编译的二进制包，这是最直接的方式。

1.  **访问 Releases 页面**：前往 [MicroBin GitHub Releases](https://github.com/szabodanika/microbin/releases) 页面。
2.  **下载对应版本**：根据你的服务器 CPU 架构（通常是 `x86_64`）和操作系统（Linux），下载最新的 `.tar.gz` 压缩包
3.  **解压并赋予执行权限**：

```shell
# 解压下载的压缩包
tar -xzf microbin-*.tar.gz

# 将解压出的 microbin 文件移动到系统路径下，方便全局调用
sudo mv microbin /usr/local/bin/

# 赋予可执行权限
sudo chmod +x /usr/local/bin/microbin
```

完成后，执行 `microbin --version` 能输出版本号即表示成功。

**方式二：通过 Cargo 安装（适合有 Rust 环境的用户）**

如果你的服务器已经安装了 Rust 工具链，可以直接用 Cargo 来编译安装，这能确保二进制文件与你的系统环境完全适配。

```bash
cargo install microbin
```
安装完成后，可执行文件通常位于 `~/.cargo/bin/microbin`。

### ⚙️ 第二步：配置环境变量

MicroBin 的所有配置都通过环境变量进行。官方提供了一个包含详细注释的 `.env` 示例文件，你可以下载后直接修改。

```bash
# 下载默认配置文件
curl -L -O https://raw.githubusercontent.com/szabodanika/microbin/master/.env
```

下载后，用文本编辑器打开 `.env` 文件，**务必根据你的实际情况修改以下几个关键变量**：

```ini
# .env 文件示例（关键配置）
# 服务器的公开访问地址，必须是最终用户访问的完整URL
MICROBIN_PUBLIC_PATH=https://paste.yourdomain.com

# 管理员账号密码，用于访问 /admin 后台
# 默认密码 m1cr0b1n 是公开的，公网部署必须修改！
MICROBIN_ADMIN_USERNAME=admin
MICROBIN_ADMIN_PASSWORD=YourStrongPassword!

# 监听地址和端口
# 如果前面有反向代理，建议绑定到 127.0.0.1 以提升安全性
MICROBIN_BIND=127.0.0.1
MICROBIN_PORT=8080

# 数据存储目录（相对于运行目录，或使用绝对路径）
MICROBIN_DATA_DIR=/var/lib/microbin/data
```
**注意**：`MICROBIN_PUBLIC_PATH` 必须与你最终通过浏览器访问的地址完全一致（包括协议、域名和子路径），否则生成的分享链接会出错。如果计划使用子路径（如 `https://domain.com/paste`），需要留意在反向代理下可能存在一些已知的路径处理问题。

### 🚀 第三步：创建 Systemd 服务（生产环境必需）

为了确保 MicroBin 在后台稳定运行并开机自启，需要将其注册为 systemd 服务。

1.  **创建专用系统用户**（推荐，遵循最小权限原则）：
    ```bash
    sudo useradd -r -s /usr/sbin/nologin microbin
    ```

2.  **准备程序目录与数据目录**：
    ```bash
    sudo mkdir -p /opt/microbin
    # 将你的 .env 文件移动到 /opt/microbin/ 下
    sudo mv .env /opt/microbin/

    # 创建数据目录并授予权限
    sudo mkdir -p /var/lib/microbin/data
    sudo chown -R microbin:microbin /var/lib/microbin
    ```

3.  **创建 systemd 单元文件**：
    ```bash
    sudo nano /etc/systemd/system/microbin.service
    ```
    将以下内容粘贴进去（参考了社区维护的模板，并做了简化）：
    ```ini
    [Unit]
    Description=MicroBin Pastebin Service
    After=network.target

    [Service]
    Type=simple
    User=microbin
    Group=microbin
    # 设置工作目录和配置文件路径
    WorkingDirectory=/opt/microbin
    EnvironmentFile=/opt/microbin/.env
    # 指定可执行文件路径
    ExecStart=/usr/local/bin/microbin
    Restart=on-failure
    RestartSec=5

    # 安全加固选项（可选但推荐）
    NoNewPrivileges=yes
    PrivateTmp=yes

    [Install]
    WantedBy=multi-user.target
    ```

4.  **启动并启用服务**：
    ```bash
    sudo systemctl daemon-reload
    sudo systemctl enable --now microbin
    sudo systemctl status microbin  # 检查服务状态
    ```

### 🌐 第四步：配置反向代理与 HTTPS

直接暴露 HTTP 端口是不安全的，务必通过 Nginx 或 Caddy 等反向代理来提供 HTTPS 访问。

**如果使用 Caddy**（配置最简单）：
```caddy
paste.yourdomain.com {
    reverse_proxy 127.0.0.1:8080
}
```
Caddy 会自动处理 HTTPS 证书和 WebSocket。

**如果使用 Nginx**：
```nginx
server {
    listen 443 ssl;
    server_name paste.yourdomain.com;

    # SSL 证书配置...

    location / {
        proxy_pass http://127.0.0.1:8080;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # 针对文件上传端点的额外配置（社区反馈的 workaround）
    location /upload {
        proxy_pass http://127.0.0.1:8080/upload;
        # ... 其他 proxy_set_header 与上面相同
    }
}
```
**注意**：社区反馈在使用 Nginx 反向代理时，文件上传功能可能需要为 `/upload` 路径单独设置一个 `location` 块才能正常工作。配置完成后，记得将 `.env` 文件中的 `MICROBIN_PUBLIC_PATH` 更新为 `https://paste.yourdomain.com` 并重启 MicroBin 服务。

### 💾 数据持久化与备份

MicroBin 的所有数据（上传的粘贴和文件）默认都存储在 `MICROBIN_DATA_DIR` 指定的目录中（例如 `/var/lib/microbin/data`）。这个目录是一个**SQLite 数据库文件**或相关数据文件。

**备份策略**非常简单：定期打包整个数据目录即可。
```bash
# 停止服务以保证数据一致性（可选，但推荐）
sudo systemctl stop microbin
# 打包备份
sudo tar -czf microbin-backup-$(date +%Y%m%d).tar.gz /var/lib/microbin/data
# 重启服务
sudo systemctl start microbin
```
将这个备份文件转移到其他存储介质上，就完成了数据的安全保障。
