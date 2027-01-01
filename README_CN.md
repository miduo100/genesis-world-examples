# 创世作品集 · 从一座灯塔开始

[English](./README.md) · 简体中文

**海湾里有一艘小帆船在等你。** 按下「开灯」，一束光就会从山崖上照向它。你可以在电脑上直接打开这幅互动插画，也可以把它放到自己搭建的[创世世界](https://github.com/miduo100/3d-virtual-world/blob/master/README_CN.md)里，让访客来点亮它。

![点灯后的海湾，光束从右侧的灯塔照向小船](./images/lighthouse.svg)

**[下载灯塔作品包](./lighthouse.zip)** · [查看完整页面代码](./lighthouse/index.html)

**[安装创世](./INSTALL_CN.md)**　这个仓库包含完整的创世核心程序，可以在个人电脑或服务器上独立部署。只想离线体验，下载上面的灯塔作品包即可。要搭建自己的世界，请下载整个仓库。

## 先玩一下，再改成自己的

1. 打开上面的作品包链接，在 GitHub 文件页选择 **Download raw file** 下载。解压后双击 `index.html`，不需要先安装创世。
2. 点击「开灯」，再点「关灯」。这份示例只演示互动和文字切换，刷新后灯会熄灭。
3. 试着让 AI 改一处细节。把解压出来的 `index.html` 交给它，再发下面这段话。

> 保留灯塔和开关。在远山上加一间小屋，开灯时小屋的窗子也亮起来。保留中英文和手机操作，所有内容仍放在一个可以离线打开的 index.html 里。

## 把作品放进自己的世界

如果你在自己的电脑或服务器上运行了创世，管理员可以在「AI 作品接入」上传原版 `lighthouse.zip`。想上传修改版，就把改好的 `index.html` 放在新 ZIP 的根目录。

填写一个未使用的标识，例如 `lighthouse`，启用作品，保留原来的首页设置。按站点设置完成登录后，访问本站的 `/play/lighthouse`，检查能否开关灯。若改了标识，网址末尾也要跟着改。

## 再试两个方向

- **搭建一座能走进去的花园。** 看[樱下茶庭的试排图与搭建提示词](https://github.com/miduo100/3d-virtual-world/blob/master/repository-profiles/ai-world-builder/README_CN.md)，让 AI 先在草稿里摆一张面向池塘的长椅。需要自己准备模型。
- **请 AI 来参观。** 跟着[智能体示例](https://github.com/miduo100/3d-virtual-world/blob/master/examples/agent-client/README.md)连接主世界，让它观察周围有什么。这个示例需要运行中的创世站点和 Node.js。

[作品接入规范](https://github.com/miduo100/3d-virtual-world/blob/master/docs/创世作品接入规范.md) · [创世平台许可](https://github.com/miduo100/3d-virtual-world/blob/master/LICENSE)
