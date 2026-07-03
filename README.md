# LINK START (blackice)

> 现代黑客风格 GRUB 2 主题 —— 虚空黑 × 霓虹蓝 HUD 界面,主打 Arch 娘。
> 字标致敬《刀剑神域》的 "Link Start!",副标题:**Arch is the best**。

![preview](preview.png)

## 设计

- **全出血立绘背景** —— ravimo 的壁纸版 Arch 娘直接铺满整屏,原图烘焙的代码浮层已融入景深;左列渐变压暗,菜单在画面上依然清晰可读
- **LINK START 霓虹字标** —— 双色字形 + 辉光 + 轻微色差分离,副标题 `[ Arch is the best ]`
- **HUD 战术面板** —— 左侧半透明启动项面板,带角标括号与表头/表尾横条
- **霓虹蓝选中条** —— 左侧发光光条 + 上下发丝线 + 右侧 HUD 括号,选中项加粗提亮
- **倒计时进度条** —— 霓虹光管样式,带发光前沿;下方 `AUTO-EXEC IN %d SEC` 倒计时读数与一行自检读出
- **清晰画师署名** —— 左下角 `./illust-by ▍_ravimo / Powered by: Krita` 以主题字体重新排版,小巧醒目
- **自带字体** —— JetBrains Mono 以 PF2 位图字体内嵌(`Blackice Term` 12/14/16 + Bold 16),无需系统字体
- **全套图标** —— 33 个启动项 class 图标(Arch/Ubuntu/Debian/Fedora/Manjaro/Windows/macOS/UEFI/Memtest/恢复模式/重启/关机等)
- **扫描线 + 胶片颗粒** —— CRT 质感,黑位不失真

调色板:虚空黑底 · 霓虹蓝 `#23AAFF` · 冰白 `#8CE1FF` · 警示红点缀

## 安装

在目标 Linux 机器上,把整个仓库拷过去后:

```bash
sudo ./install.sh
```

脚本会自动:复制主题到 `/boot/grub/themes/blackice`、备份并修改 `/etc/default/grub`
(设置 `GRUB_THEME` 与 `GRUB_GFXMODE`)、重新生成 `grub.cfg`。

### 手动安装

```bash
sudo cp -r blackice /boot/grub/themes/
# /etc/default/grub 中设置:
#   GRUB_THEME="/boot/grub/themes/blackice/theme.txt"
#   GRUB_GFXMODE="1920x1080,auto"
sudo grub-mkconfig -o /boot/grub/grub.cfg   # Debian/Ubuntu 用 update-grub
```

> 标准的 `/etc/grub.d/00_header` 会自动加载主题目录下所有 `.pf2` 字体,无需额外配置。
> 非 1080p 屏幕也没问题:背景按比例拉伸,布局全部使用百分比定位。

## 目录结构

```
blackice/            主题本体(直接部署这个目录)
├── theme.txt        主题定义
├── background.png   1920x1080 背景(立绘 + HUD 面板 + 署名已烘焙)
├── *.pf2            内嵌字体 Blackice Term(JetBrains Mono 转制)
├── select_*.png     选中条九宫格切片
├── progress_*.png   进度条框架/高亮切片
├── sb_*.png         滚动条切片
├── terminal_box_*   GRUB 命令行(按 C)的面板切片
└── icons/           启动项图标(按 menuentry 的 --class 匹配)
tools/
├── gen_assets.py    程序化生成全部图片资源(Pillow)
└── gen_pf2.py       纯 Python 的 GRUB PF2 字体生成器
image.png            壁纸版立绘原图(重新生成背景时需要)
x11.txt              可选的背景代码水印素材(默认关闭)
install.sh           Linux 安装脚本
preview.png          效果预览(模拟 GRUB 的 1-bit 字体渲染)
```

## 定制

所有视觉资源都是代码生成的,改 `tools/gen_assets.py` 顶部的调色板常量
(`ACCENT` / `CYAN` / `RED` 等)后重跑两个脚本即可换配色;
换立绘则替换 `ART_SRC` 指向的图片(并按需调整 `ERASE_RECTS` 遮盖区);
想要 x11.txt 代码水印,在 `make_background()` 里恢复 `draw_x11_code(ov)` 调用即可:

```bash
python tools/gen_pf2.py      # 需要系统装有 JetBrains Mono Nerd Font
python tools/gen_assets.py   # 需要仓库根目录有立绘原图
```

注意:`theme.txt` 中 boot_menu 的定位百分比与背景中烘焙的面板是对齐的,
若要移动菜单位置,需同步修改 `gen_assets.py` 里的 `PANEL` / `MENU` 常量。

## 致谢

- Arch 娘立绘:[ravimo — pixiv 101776734](https://www.pixiv.net/artworks/101776734)
- 字体:[JetBrains Mono](https://www.jetbrains.com/lp/mono/)(SIL Open Font License 1.1)
- 其余图片资源均为程序化原创生成
