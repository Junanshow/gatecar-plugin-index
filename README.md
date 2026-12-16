# GateCar 社区插件目录

收录社区提交的 GateCar 插件。插件作者通过 Pull Request 投稿，维护者审核合并后，用户即可在软件中浏览收录条目。

## 添加到 GateCar

打开“插件市场 → 索引来源”，粘贴下面的地址，点击“添加索引”，然后浏览来源。

```text
https://raw.githubusercontent.com/chenlz125/gatecar-plugin-index/main/index.json
```

### 穿针引线插件 · 场地工作室 3.3.0

[下载安装包](https://github.com/chenlz125/gatecar-thread-the-needle/releases/download/v3.3.0/thread-the-needle.zip) · [版本说明与校验值](https://github.com/chenlz125/gatecar-thread-the-needle/releases/tag/v3.3.0) · [安装与排错](https://github.com/chenlz125/gatecar-thread-the-needle/blob/v3.3.0/LOCAL-SETUP.md) · [规则与验收](https://github.com/chenlz125/gatecar-thread-the-needle/blob/v3.3.0/sdk/规则与验收.md)

Windows x64，GateCar 1.4.5 起。可从本索引安装，或在「插件市场 → 安装插件 → 本地插件包」选择下载的 ZIP。内置 Godot 4.6.3、Jolt 物理、Python 和 C/C++ 工具链，安装后直接试跑，无需另装游戏引擎或登录账号。

打开「场地工作室 → 场地编辑」，选「小门 270 mm」后点「Godot 试车」。可放 3–10 扇门，填写预排路线或由插件生成练习路线。支持重复穿门、计时判罚、CCD 与模拟 PAL、圆柱推移和倾倒、网格负压、日志标定与回放。小门和 9–10 门在插件中使用。原版双车型地图入口仍保留。

升级前请导出场地、设置与回放。索引保留 2.2.0 和适用于 GateCar 1.4.4 的 2.1.0。

也可以使用“插件市场 → 安装插件”的 GitHub 仓库地址或本地 ZIP 入口安装插件。

## 提交插件

先阅读 [投稿说明](CONTRIBUTING.md)，Fork 本仓库，在 `index.json` 添加条目并发起 Pull Request。插件源码放在作者自己的公开 GitHub 仓库，每个版本固定到完整的提交 SHA。

新增版本同样通过 Pull Request 审核。自动检查通过后，维护者还会检查插件内容、安装情况和适用车型。插件安装后可能执行本机代码，请阅读源码并确认作者和用途。

## 开发与校验

- [GateCar 项目](https://github.com/qq735/gatecar-simulator)
- [V2 插件开发指南](https://github.com/qq735/gatecar-simulator/blob/main/docs/PLUGIN_KERNEL.md)
- [V1 插件开发指南](https://github.com/qq735/gatecar-simulator/blob/main/docs/PLUGIN_DEVELOPMENT.md)

本地使用 Python 3.12 或更新版本检查索引格式。

```sh
python tools/validate_index.py
python tools/validate_index.py --check-commits
```

第二条命令还检查仓库是否公开、固定提交是否存在。索引元数据与本仓库校验代码采用 MIT 许可证，插件采用各自仓库声明的许可证。
