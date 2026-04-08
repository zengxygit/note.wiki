Welcome to the note wiki!
# 一 wsl相关
如下的命令均在cmd环境下执行
## 1 验证wsl可用，输出显示你装过的OS，状态为Running，版本是2
```
wsl --list --verbos
```
如果之前安装过某个操作系统，比如我之前装过ubuntu，嫌因包大第一次初始化速度慢，可以卸载，选择安装短小的Debian
## 2 注销已经安装的Ubuntu
```
wsl --unregister Ubuntu
wsl --shutdown
```
## 3 安装Debian
```
wsl --install -d Debian
```
开始下载该os然后初始化过程，最后要你输入你的用户名和密码，之后就进入了该os，如果遇到关机后再启动时，默认Debian没Running启动，需要手动执行如下命令。如果想退出，则：exit
## 4 启动Debian
```
wsl -d Debian
```
## 5 更新系统
```
sudo apt update -y
```
# 二 安装docker
## 1 先要安装相关依赖
```
sudo apt install -y ca-certificates curl gnupg
sudo apt install -y lsb-release
```
## 2 添加docker源
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/debian $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
## 3 安装docker cli， 安装前需先更新
```
sudo apt update
sudo apt install -y docker-ce-cli docker-ce
```
## 4 为以后执行docker命令不用再sudo，把docker加入到用户组
```
sudo usermod -aG docker $USER
```
## 5 测试docker是否可用，这是它官方的一个例子：启动临时一个容器，运行后删除
```
docker run --rm hello-world
```

## 6 wsl重启时，docker没有自启，需要手启，则
```
sudo service docker start
```
# 三 docker简单命令
## 1 查看本地镜像
```
docker images
```
## 2 查看运行中的容器

```
docker ps
```
## 3 再测试一个例子，运行一个Ngix服务
docker run -d -p 8080:80 nginx
可以在宿主机上访问本地：8080
## 4 进入一个容器，执行一段命令
```
docer exec -t 容器id bash
```
# 四 容器开发
## 1 进入到home目录下，clone这个仓库
cmd下：
```
cd ~
git clone https://github.com/microsoft/vscode-remote-try-python.git
```
## 2 vscode 安装wsl插件
在插件里找到Microsoft发布的wsl插件安装上
## 3 vscode 安装dev container插件
在插件里找到Microsoft发布的Dev Containers插件安装上
## 4 vscode 连wsl并进入该目录
wsl连到clone好的仓库的根目录下，第一次初始化会在wsl的debian系统里安装vscode相关服务等
## 5 打开工程以容器开发方式
f1 弹出的搜索框里，搜：dev container reopen forderx... 如果成功后，这个仓库里的文件路径，从wsl里debian的仓库目录位置，变为/workspaces/.....
## 6 验证是否成功
它第一次容器开发方式打开这个目录时候，vscode会识别到devcontainer.json然后下载python等初始化相关环境，等都完成后，可以按F5，在app.py中在路由必经地加断点，然后在终端输出的日志里，点击弹出的网址，在宿主机上会去访问这个url，看这个断点是否能进。












