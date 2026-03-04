# XDU-Course-Sniper

本脚本改进自此项目：https://github.com/Sdl-Jenny/ykt

原版存在bug，所以在此基础上进行了修改

> Python 脚本：通过雨课堂 WebSocket 二维码登录获取会话，拉取课程/章节视频列表，并向 `video-log/heartbeat` 上报心跳以推进观看进度（研究用途）。[web:17]

## 免责声明（必读）

本项目仅用于学习研究网络协议、自动化测试与个人技术交流。雨课堂/学校课程通常禁止刷课或绕过学习要求，请遵守平台规则与课程要求，使用本项目产生的一切后果由使用者自行承担。[web:17]

---

## 功能特性

- WebSocket 二维码登录：连接 `wss://www.yuketang.cn/wsapp` 发送 `requestlogin` 获取 `ticket`，下载二维码图片并在本地打开扫码。[web:17]
- 会话登录：扫码后获取 `Auth` 与 `UserID`，POST 到 `https://www.yuketang.cn/pc/web_login` 完成 Web 登录态写入。[web:17]
- 课程选择：请求课程列表接口（`/v2/api/web/courses/list?identity=2`），命令行输入序号选择课程。[web:17]
- 遍历章节视频：请求 leaf 信息拿到 `duration/ccid` 等媒体字段，按章节循环处理。[web:21]
- 进度推进：循环提交 `https://www.yuketang.cn/video-log/heartbeat/` 并查询进度接口直到显示完成或达到重试上限。[web:21]

---

## 运行环境

- Python 3.8+（推荐）
- 依赖：`requests`、`websockets`（其余为标准库）[web:22]

安装依赖：

```bash
pip install -U requests websockets
```

## 快速开始

1. 运行脚本

```bash
python main.py
```

2. 微信扫码登录后，按提示输入课程序号开始执行。脚本会在当前目录生成并打开二维码图片（例如 `sunci.png`）。

## 已知限制

- 接口字段与页面结构可能随雨课堂更新而变化，脚本可能需要同步维护才能使用。[web:17]
- 部分 leaf 可能不是视频或不含 media 字段，当前逻辑会直接跳过（`continue`）。[web:21]
