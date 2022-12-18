# 准备

在搭建 XDbot 的过程中您可能需要用到以下工具

1. 一台服务器
2. XDbot 源代码
3. Python3
4. pip3
5. MySQL
6. phpMyAdmin
7. go-cqhttp
8. 您的脑子
9. 您的双手
10. 一个能正常使用的浏览器

虽然我们不能保证您在准备完成并按下文步骤操作能100%成功搭建

## 出现的一些概念

- 配置文件：`XDbot源码/XDbot/src/plguins/Core/__config__.py`
- 娱乐模块配置：`XDbot源码/XDbot/src/plguins/Core/__config__.py`
- env文件：Nonebot生成的`.env.prod`(部分环境下为`.env.dev`)文件，位于`XDbot源码/XDbot目录下`
- XDbot目录：`XDbot源码/XDbot`目录
- XDbot源码（目录）：XDbot 源代码根目录

# 开始搭建

## 一、解压源代码

新建一个目录用于存放 XDbot，并将 XDbot源代码 全部解压到目录中

您也可以直接使用 git 克隆源代码

```bash
# Git
git clone http://github.com/This-is-XiaoDeng/XDbot.git

# Github CLI
gh repo clone This-is-XiaoDeng/XDbot
```

## 二、安装依赖

我们建议您先创建一个虚拟环境用于存放 XDbot 所依赖的包

```bash
pip3 install virtualenv
virtualenv venv

# Linux
source venv/bin/activate.{对应shell名称}

# Windows
venv\Scripts\activate.bat
```

之后。您可以使用 pip3 指令安装依赖

```bash
pip3 install -r requirememts.txt
pip3 install pyautogui
pip3 install pymysql
```

同时，您需要安装并配置 MySQL（我们建议使用 phpMyAdmin 作为 MySQL 管理器），本文不会告诉您如何安装

## 三、配置  go-cqhttp

您可以前往 [go-cqhttp 官网](https://go-cqhttp.org) 下载 go-cqhttp 的二进制可执行文件，我们建议您额外创建一个文件夹用于存放 go-cqhttp 及其配置

使用 `./go-cqhttp` 指令可以启动  go-cqhttp，go-cqhttp 应该会输出以下文本

```bash
xiaodeng@xiaodeng-pc ~/W/go-cqhttp4> ./go-cqhttp
未找到配置文件，正在为您生成配置文件中！
请选择你需要的通信方式:
> 0: HTTP通信
> 1: 云函数服务
> 2: 正向 Websocket 通信
> 3: 反向 Websocket 通信
请输入你需要的编号(0-9)，可输入多个，同一编号也可输入多个(如: 233)
您的选择是:
```

请选择：3，之后可以使用`Ctrl+C`退出

go-cqhttp 会自动创建 go-cqhttp配置文件（`config.yml`），使用编辑器打开 go-cqhttp 配置文件

将`accout.uin`修改为您的机器人的QQ号<br>
将`accout.password`修改为您机器人的QQ的密码<br>
将`servers`改成下面这样

```yaml
# 连接服务列表
servers:
  # 添加方式，同一连接方式可添加多个，具体配置说明请查看文档
  #- http: # http 通信
  #- ws:   # 正向 Websocket
  #- ws-reverse: # 反向 Websocket
  #- pprof: #性能分析服务器
  # 反向WS设置
  - ws-reverse:
      # 反向WS Universal 地址
      # 注意 设置了此项地址后下面两项将会被忽略
      universal: ws://[::]:8192/onebot/v11/ws
      # 重连间隔 单位毫秒
      reconnect-interval: 3000
      middlewares:
        <<: *default # 引用默认中间件
```

> 您可以将`8192`改成任何一个您喜欢的未被占用的端口，并记住它

之后，您需要再次启动 go-cqhttp

## 四、配置 XDbot 

回到 XDbot目录，使用`python bot.py`启动它，当 Nonebot2 输出类似以下内容时代表启动已经完成，您可以用`Ctrl+C`关掉它了

```bash
12-18 17:20:30 [INFO] uvicorn | Started server process [6579]
12-18 17:20:30 [INFO] uvicorn | Waiting for application startup.
12-18 17:20:30 [INFO] uvicorn | Application startup complete.
```

之后，您需要修改 `XDbot目录/.env.prod` 文件，并再次启动

```ini
HOST=0.0.0.0
PORT={刚刚 go-cqhttp 反向 ws 的端口}
SUPERUSERS=["{您的QQ号}"]
```

如果配置成功，go-cqhttp 会输出类似以下内容

```bash
[2022-12-18 17:24:59] [INFO]: 已连接到反向WebSocket Universal服务器 ws://[::]:8192/onebot/v11/ws
```

> 8192 为刚刚配置的端口，因人而异

## 五、修改 XDbot 配置

您可以根据注释修改 XDbot 插件配置，下面是部分接口的申请方法

### 腾讯翻译api

XDbot 使用的翻译api由[木小果API](https://api.muxiaoguo.cn)提供，可自行申请「腾讯翻译」接口并将获得的`api_key`填入`translate.api_key

### 在线运行代码api

XDbot 使用的在线运行代码API由[glot](https://glot.io)提供，可自行申请token并填入`code.token`中

## 六、配置 MySQL

> 温馨提示：这部分稍微有点复杂

待补充

## 七、配置娱乐模块

待补充

## 八、配置超级搜索模块

待上线

## 九、完成

恭喜，您的 XDbot 搭建完成！
















