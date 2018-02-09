# 基本探索
## 1.安装nodejs
 
1. 去官网下载最新版本,用终端连接到腾讯云,采用xshell的SFTP服务上传到`cd /usr/local/src`这个位置.
1. 解压缩'tar xvf 对应的版本nodejs就可以了.

示例:
[![image.png](https://s19.postimg.org/a53c5khmb/image.png)](https://postimg.org/image/3re92bcq7/)
## 2.映射路径的实现


  - 要映射node,`ln -s /usr/local/src/node-v8.9.3-linux-x86/bin/node /usr/local/bin/node` 
  - 要映射npm,`ln -s /usr/local/src/node-v8.9.3-linux-x86/bin/npm /usr/local/bin/npm`
  - 要映射hexo,`ln -s /usr/local/src/node-v8.9.3-linux-x86/bin/hexo /usr/local/bin/hexo`

记住`/usr/local/bin`目录下不要有别的东西,否则你不能成功映射,这样就可以全局的使用nodejs,npm,hexo的命令了.

编辑nodejs环境:

```
# 编辑 /etc/profile (使用vim)
vim /etc/profile
# 在底部添加 PATH 变量
export PATH=$PATH:/usr/local/node/bin
# 保存退出，先按exit键，再按shift+：
wq
# 最后保存并使其生效即可
source /etc/profile
```
## 3.插件的安装

```
# 创建目录
mkdir hexo
# 切换目录
cd hexo
# 安装Git(已安装可跳过)
yum install git-core
# 安装 Hexo
npm install -g hexo-cli
# 初始化 Hexo
hexo init

下面的插件可选择安装
npm install hexo-generator-index --save
npm install hexo-generator-archive --save
npm install hexo-generator-category --save
npm install hexo-generator-tag --save
npm install hexo-server --save
npm install hexo-deployer-git --save
npm install hexo-deployer-heroku --save
npm install hexo-deployer-rsync --save
npm install hexo-deployer-openshift --save
npm install hexo-renderer-marked --save
npm install hexo-renderer-stylus --save
npm install hexo-generator-feed --save
npm install hexo-generator-sitemap --save
```
## 4.理论上可行了
如果只是单纯的写博客,就在_post目录下面写blog.md,等众多分类,都可以.
```
hexo g
生成文件
hexo s
发布到本地服务,这是供测试用的,http://127.0.0.1:4000或者http://云主机外网IP:4000
hexo d
发布到远程服务
```
但是远远不够,怎么着也要走远一点.

## 5.中级探索

这个时候就要好好的耍耍了.

### 1.关联git
  
- 安装git
  `yum install git `

- 创建git账户 
 ``` 
 bash 
   adduser git 
   chmod 740 /etc/sudoers 
   vim /etc/sudoers 
 ```
- 往sudeoers里面添加内容,首先我们需要找到   
```
## Allow root to run any commands anywhere 
         root ALL=(ALL) ALL 

在这句话下面添加
         git ALL=(ALL) ALL 

保存退出并改回权限 `chmod 400 /etc/sudoers `
```
       

- 设置git账户密码     
`sudo passwd git` ,接下来就可以输入新密码了.

- 配置ssh秘钥
```
用过git的你肯定知道,在github需要配置ssh秘钥.就存在你的本地电脑,需要你复制到你的github秘钥管理上面.

同样的我们也需要这个秘钥.
```
本地秘钥`id_rsa.pub`在这个位置<br>
![image.png](https://s19.postimg.org/xkl9avjcz/image.png)
```         
切换至git用户，创建 ~/.ssh 文件夹和 ~/.ssh/authorized_keys 文件，
并赋予相应的权限 
 su git 
  mkdir ~/.ssh 
  vim ~/.ssh/authorized_keys 
然后将本地电脑中执行`cat ~/.ssh/id_rsa.pub | pbcopy` ,将公钥复制粘贴到 `authorized_keys`
  
  chmod 600 ~/.ssh/authorzied_keys 
  chmod 700 ~/.ssh 
```
- 在本地终端中测试是否能免密登录git 
```
ssh -v git@SERVER

其中SERVER为填写自己的云主机IP
```
### 2.开始使用hexo
```
- 创建目录 
bash 
# repo 作为为git仓库目录 
mkdir -R /var/repo 
# hexo 作为网站根目录 
mkdir -R /var/www/hexo 
```
- 配置nginx
首先输入ngixn -t找到配置文件，我的是在/etc/nginx/nginx.conf，配置SERVER
```
 server {
        listen       80;
        # server_name 填写自己的域名
        server_name  www.fayne.cn;
        # 这里root填写自己的网站根目录
        root         /var/www/hexo;
        index index.html index.php index.htm;
        #/usr/local/tomcat/webapps/Forum

        # Load configuration files for the default server block.
        include /etc/nginx/default.d/*.conf;
         location / {
        }
        location ~ .php$ {
        }

        error_page 404 /404.html;
            location = /40x.html {
        }

        error_page 500 502 503 504 /50x.html;
            location = /50x.html {
        }
}
```

## ssl证书的实现

[腾讯云API](https://cloud.tencent.com/document/product/400/4143)
由于我使用的nginx反向代理,所以只实现了nginx认证.

Nginx原文指导
```
更新Nginx根目录下 conf/nginx.conf 文件如下：

 server {
        listen 443;
        server_name www.domain.com; #填写绑定证书的域名
        ssl on;
        ssl_certificate 1_www.domain.com_bundle.crt;#在这输入证书正确路径
        ssl_certificate_key 2_www.domain.com.key;#在这输入证书正确路径
        ssl_session_timeout 5m;
        ssl_protocols TLSv1 TLSv1.1 TLSv1.2; #按照这个协议配置
        ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:HIGH:!aNULL:!MD5:!RC4:!DHE;#按照这个套件配置
        ssl_prefer_server_ciphers on;
        location / {
            root   html; #站点目录
            index  index.html index.htm;
        }
    }

1.需要你引进nginx证书,就2个东西,一个是crt结尾的,一个是.key结尾的.把它们放入到cd /etc/nginx/cof.d文件夹下,并部署在上面文件对应之处.
2.重启nginx服务.
```

## 参考文章

[nodejs关联映射](https://www.cnblogs.com/baby123/p/6955396.html)
[]()
