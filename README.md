# Gazebo Jetty 汉化包（gz-zh）

把 [Gazebo](https://gazebosim.org/) 的图形界面（`gz sim` / `gz gui`）汉化成中文。

- **上游版本**：Gazebo Jetty（`gz-sim 10.7.0` / `gz-gui 10.2.0`）
- **目标系统**：Ubuntu 26.04（resolute）+ ROS 2 Lyrical 或裸装 gz-jetty
- **汉化覆盖**：界面文案 99%（主窗口、☰ 菜单、右键菜单、实体树、组件检查器、全部 GUI 插件面板）
- **不改系统包**：所有文件装在独立目录，删掉即恢复

> ⚠️ 上游没有做 i18n，本包是通过「补丁 + 翻译词表 + 重新编译 GUI」实现的，属于 fork 性质的汉化。

---

## 一、两种安装方式，先选一种

| | 预编译包（省事） | 源码编译（通用） |
|---|---|---|
| 适用 | 和打包机**同版本 Gazebo、同系统、装到同一路径** | 任何 Ubuntu 26.04 机器 |
| 耗时 | 1 分钟 | 20–40 分钟（编译） |
| 依赖 | 系统已装 `gz-jetty` | 系统已装 `gz-jetty` + 开发包 + 编译工具 |
| 限制 | 库里的 install prefix 是编进去的，换路径时 Quick Start 预设列表可能为空 | 无 |

**如果你只是自己用，用预编译包**；**要发给别人，建议给源码包**。

---

## 二、预编译包安装

```bash
tar xzf gz-zh-<版本>.tar.gz
cd gz-zh-<版本>
./install.sh                 # 默认装到 ~/gz-zh
# 或指定目录：./install.sh /data/apps/gz-zh
```

装完：

```bash
gz-zh sim                                   # 空世界
gz-zh sim /usr/share/gz/gz-sim/worlds/lights.sdf   # 推荐：有模型的轻量世界
```

应用菜单里也会出现「Gazebo 仿真（中文）」。

**卸载**：

```bash
rm -rf ~/gz-zh ~/bin/gz-zh ~/.local/share/applications/gz-zh-sim.desktop
```

---

## 三、源码编译安装（可移植、可跟进上游版本）

```bash
# 0) 依赖（一次）
sudo apt install -y cmake g++ libgz-sim10-dev libgz-gui10-dev

# 1) 源码包解压后
cd gz-zh-src
./scripts/get-qt-tools.sh      # 拿 Qt6 的 lupdate/lrelease（解包到 .tools/，不需要 root）
./scripts/fetch-src.sh all     # 下载并 SHA256 校验上游源码（~175MB，多线程分段下载）
./scripts/apply-zh.py --all    # 打 QML 补丁：包 qsTr + 注入翻译加载 + 显示映射
./scripts/apply-zh-cpp.py      # 打 C++ 补丁：插件标题、少量提示文案
./scripts/build.sh all         # 编译并装到 ./prefix（不碰系统）
./scripts/gen-ts.py            # lupdate → 词表 → .qm（覆盖率会打印出来）
./scripts/gen-gui-config.py    # 汉化默认 GUI 布局文件
./scripts/install-zh.sh        # 生成启动器 + 补齐 world/缩略图资源
```

然后 `./prefix/bin/gz-zh sim`。

---

## 四、怎么确认跑的是汉化版

```bash
# 1) 进程加载的插件路径应该在安装目录下
pid=$(pgrep -f gz-sim-gui-client | tail -1)
grep -c "<安装目录>/lib/gz-sim-10/plugins" /proc/$pid/maps   # > 0
grep -c "/usr/lib/x86_64-linux-gnu/gz-sim-10/plugins"        # 应该是 0

# 2) 命令行验证
gz-zh sim -v 4 2>&1 | grep "gz-zh debug"
# 期望：gz-zh debug: load ok, GzCard/Settings -> 设置
```

界面上：右上角「+」插件菜单、☰ 菜单、实体树、组件检查器都应该出现中文。

---

## 五、继续补充/修正翻译（不用重新编译）

译文全部在 `translations/zh_CN.tsv`，格式是 `英文<TAB>中文`。

```bash
vim translations/zh_CN.tsv      # 加一行
./scripts/gen-ts.py             # 重新生成 .qm
./scripts/install-zh.sh         # 装到 prefix（预编译包里是直接覆盖 prefix/share/gz-zh/*.qm）
# 重启 Gazebo 生效
```

`./scripts/gen-ts.py --stats` 看覆盖率。

---

## 六、已知限制（重要）

1. **数据名不翻**：实体名（`box_link`、`ground_plane`…）、属性值（`point`、`ode`）、世界文件名。
   它们在 SDF / 话题 / 服务里是同一个标识，翻了对不上文档和脚本。
   常见的默认名（默认/地面/立方体/立方体连杆…）做成了**仅显示**的映射，内部标识不变。
2. **日志、命令行输出保持英文**。
3. **预编译包的路径依赖（已大幅缓解）**：启动器通过 `GZ_ZH_INSTALL_PREFIX` 让汉化版从安装目录加载 GUI 插件，
   实测换到 `/tmp/gztest` 这种完全不同的路径也能正常加载 55 个插件。
   仍有两处上游写死的路径：**Quick Start 的世界预设列表**（世界目录由编译时 prefix 决定）
   以及个别 gz-gui 插件可能仍指向原路径。前者用 `gz-zh sim <文件.sdf>` 直接开世界即可完全绕开。
4. **未汉化**：Qt 自身个别对话框（已加载 `qtbase_zh_CN`，大部分是中文）、第三方插件。
5. 中文比英文宽，个别面板可能文字截断，欢迎提 PR 调整。

---

## 七、许可

- Gazebo 本体为 **Apache-2.0**；本包是对其源码的修改再分发，遵循同一许可。
- 分发时请保留 [`LICENSE`](LICENSE) 与 [`NOTICE`](NOTICE)（其中说明了「经过界面汉化修改」）。
- 本包不包含上游源码，只包含编译产物、补丁脚本和翻译词表。
