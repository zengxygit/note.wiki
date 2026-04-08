# 一 dev container cli安装和配置
在wsl和相关vscode的dev container插件安装基础上，如果想对一个容器开发进行配置，需要参考这个
https://github.com/devcontainers/cli

## 安装
进入wsl
```
wsl
```
执行脚本
```
curl -fsSL https://raw.githubusercontent.com/devcontainers/cli/main/scripts/install.sh | sh
```

## 配置环境变量
需要将该环境变量配置到.bashrc，这样wsl命令行方式和vscode wsl远程+起新终端方式都能访问到：
```
export PATH="$HOME/.devcontainers/bin:$PATH"
echo 'export PATH="$HOME/.devcontainers/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc
```

## 验证是否安装成功
```
devcontainer --version
```
启一个新终端，敲如上命令，如果能正确显示版本号，即安装、环境变量设置成功

# 二 dev container cli应用
以python的代码工程为例，从零新建一个项目到发布过程中的使用
## 从零创建的新项目
 1. 初始化一个git工程

```
mkdir my-python-app
cd my-python-app
git init
```
2.  创建

从官方的一套python开发容器的模版来生成, 如果配置的是python的3.13版本+debian系统下：
```
devcontainer templates apply \
  --workspace-folder . \
  --template-id ghcr.io/devcontainers/templates/python:latest \
  --template-args '{"imageVariant":"3.13-trixie"}'
```
参数解析
```
该命令是表示应用devcontainer的一个模版到当前工程，模版参数是：--workspace-folder . 表示应用到当前目录；--template-id ghcr.io/devcontainers/templates/python:latest 表示应用哪个官方的模版，它的语法是： <registry>/<namespace>/<template>:<tag> ； ghcr.io 代表GitHub Container Registry ； devcontainers/templates 代表官方模板集合命名空间 ； python 代表模版名称 ； latest 代表最新版本
```


3. 增加和修改工程配置文件

构建后目录结构：
```
my-python-app/
├── .devcontainer/
│   ├── devcontainer.json       # Dev Container 配置文件
│   └── Dockerfile              # 容器构建文件（可选）
├── src/                         # 源代码目录
│   └── __init__.py
├── tests/                       # 测试目录
│   └── test_example.py
├── pyproject.toml              # Python 项目配置（推荐使用）
├── requirements.txt            # 依赖列表（可选）
└── README.md
```

4. 修改容器配置文件devcontainer.json：

修改.devcontainer/devcontainer.json配置文件：
```
{
  "name": "Python App",
  // Or use a Dockerfile or Docker Compose file. More info: https://containers.dev/guide/dockerfile
  "image": "mcr.microsoft.com/devcontainers/python:3.13-trixie",
  
  // 工作目录
  //"workspaceFolder": "/workspaces/my-python-app",
  
  // 容器创建后执行的命令
  //"postCreateCommand": "pip install --user -r requirements.txt",
  "postCreateCommand": "pip install -e .[dev]",
  // 容器启动时执行的命令
  //"postStartCommand": "",
  
  // 连接到容器时执行的命令
  //"postAttachCommand": "",
  
  // 非 root 用户名
  //"remoteUser": "vscode",
  
  // 端口转发配置
  "forwardPorts": [5000, 8000],
  "portsAttributes": {
    "5000": {
      "label": "Application",
      "onAutoForward": "notify"
    }
  },
  
  // VSCode 扩展和设置
  "customizations": {
    "vscode": {
      "extensions": [
        "ms-python.python",
        "ms-python.vscode-pylance",
        "ms-python.debugpy"
      ],
      
    }
  }
  
//   // Dev Container Features（可选的工具和运行时）
//   "features": {
//     "ghcr.io/devcontainers/features/git:1": {},
//     "ghcr.io/devcontainers/features/docker-in-docker:2": {}
//   },
  
//   // 挂载（如保持 bash 历史记录）
//   "mounts": [
//     "source=my-python-app-bashhistory,target=/home/vscode/commandhistory"
//   ]
}
```
参考网址：https://containers.dev/implementors/json_reference/

5. 修改项目依赖配置文件pyproject.toml
```
[project]
name = "my-python-app"
version = "0.1.0"
description = "A Python application"
dependencies = [
    "requests>=2.28.0",
    "pytest>=7.0.0",
]

[project.optional-dependencies]
dev = [
    "black==23.1.0",
    "pylint==2.16.2",
    "pytest-cov==4.0.0",
]

[build-system]
requires = ["setuptools", "wheel"]
```

6. 启动开发容器
```
devcontainer up --workspace-folder .
``` 
这一步会根据 （1）.devcontainer/devcontainer.json 配置构建或拉取容器镜像（2）启动容器（3）挂载工作目录（4）执行 postCreateCommand 中的初始化命令

7. 在容器内开发使用：
   ```
   devcontainer exec xxx
   ```
   
   比如：

  ```
  //运行测试
  devcontainer exec --workspace-folder . pytest tests/
  // 运行代码检查
  devcontainer exec --workspace-folder . pylint src/
  // 代码格式化
  devcontainer exec --workspace-folder . black src/ tests/
  // 运行应用
  devcontainer exec --workspace-folder . python -m src.main
  // 进入容器 shell
  devcontainer exec --workspace-folder . /bin/bash
  // 在容器内运行 Python
  devcontainer exec --workspace-folder . python
   ```
8. 预构建：
```
devcontainer build --image-name my-python-app:latest --workspace-folder .
```




