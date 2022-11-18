您可以通过自行搭建或使用现有帐号来使用 XDbot

## 搭建

XDbot 基于 `nonebot2`+`onebot v11` 编写，您只需要3步即可搭建 XDbot

1. 克隆仓库
2. 安装依赖
3. 运行 bot

> 您需要先安装 [Python3](https://python.org) 和 pip 来构建 XDbot

```bash
git clone https://github.com/This-is-XiaoDeng/XDbot.git
cd XDbot
python3 -m pip install -r requirements.txt
cd XDbot
python3 bot.py
```

此外，您还需要使用`go-cqhttp`类的软件让您的 XDbot 链接到您自己的腾讯QQ账户，默认反向 WebSocket 地址为 `ws://127.0.0.1:8192/onebot/v11/ws`

### 配置文件

XDbot 核心插件配置文件为 `XDbot/src/plugins/Core/__config__.py`，可更改XDbot大部分插件的设置，我们建议您在投入使用前根据注释适当修改这个文件


## 使用现成

您也可以使用已经搭建好的 XDbot，只需要将其中任意一个账户添加到您自己的群聊即可

| QQ              | 备注                |
|-----------------|--------------------|
| `3457603681`    | 官方机器人           |