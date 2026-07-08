# deepin-devicemanager AT-SPI Tree

Captured on 2026-07-08 in an X11 session.

Environment:
- `DISPLAY=:0`
- `XDG_SESSION_TYPE=x11`
- `AT_SPI_BUS_ADDRESS=unix:path=/run/user/<uid>/at-spi/bus_0`
- `QT_ACCESSIBILITY=1`
- `QT_LINUX_ACCESSIBILITY_ALWAYS_ON=1`

Notes:
- `youqu-mcp` dogtail-based AT-SPI helpers failed in this environment, so the tree below was captured with the `pyatspi` fallback described by the generator skill.
- DTK titlebar controls expose internal names instead of translated labels.
- The main menu and theme submenu are exposed as popup menus and can be automated with menu-path refs.

## Main Window

`frame: 'DMainWindow'`

Key children:
- `panel: 'DMainWindowTitlebar'`
- `layered pane: ''`
- `filler: 'DMainWindowTitleShadowLine'`

Titlebar controls:
- `button: 'DTitlebarDWindowOptionButton'`
- `button: 'DTitlebarDWindowMinButton'`
- `button: 'DTitlebarDWindowMaxButton'`
- `button: 'DTitlebarDWindowCloseButton'`

Top tabs:
- `check box: '硬件信息'`
- `check box: '驱动管理'`

Hardware category list items:
- `概况`
- `处理器`
- `主板`
- `内存`
- `显示适配器`
- `音频适配器`
- `存储设备`
- `网络适配器`
- `鼠标与指针设备`
- `键盘`
- `显示设备`
- `打印机`

Driver-management list items:
- `驱动安装`
- `驱动备份`
- `驱动还原`

Transient state in the captured session:
- loading label: `正在载入...`
- retry panel button: `重新检测`
- prompt label: `请重新检测或反馈给我们`

## Dialog

`dialog: ''`

Key children:
- `button: '确 定'`
- `button: '反馈'`
- `label: 'DDialogTitleLabel'`
- `label: 'DDialogMessageLabel'`

## Menus

Main menu (`popup menu: 'DTitlebarMainMenu'`):
- `主题`
- `帮助`
- `关于`
- `退出`

Theme submenu (`popup menu: 'DTitlebarThemeMenu'`):
- `浅色`
- `深色`
- `跟随系统`
