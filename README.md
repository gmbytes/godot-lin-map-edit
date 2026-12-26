# Godot Lin Map Edit

Godot 4.8 编辑器的六边形大地图工作区。Lin 原生扩展在主界面注册「地图」页签。当前支持 Windows x64 的 HYGD 策划主图。地图、赛季表和图块从本地 Unity 工程读取，仓库不含项目数据。

## 打开

在 [godot-lin](https://github.com/gmbytes/godot-lin) 工作区根目录运行，插件位置为 `plugins/godot-lin-map-edit`。根 Just 命令按框架版本组装原生绑定、编译编辑器 DLL，并在 `bin/map-edit/host/` 启动专用 Godot 工程。运行前关闭同一宿主的旧窗口，以便 Windows 释放 DLL。

```text
just map-edit D:/projects/client
```

也可以执行 `just map-edit`。首次通过「项目」选择包含 `Assets/WorldMapEditor` 的 client 根目录。之后自动打开最近的地图。只需 Godot 和 Lin，日常编辑无需启动 Unity。独立下载本仓库时，`lin.toml` 引用的 `godot` 包需要由主仓库组装。

## 操作

1. 顶部列表切换策划主图。小地图点击定位，画布双击放大。「全图」恢复全景。搜索框输入 `521,386`、城名或城池 ID 后按回车。再次回车切换同名结果。
2. 滚轮以光标为中心缩放。右键、中键或空格加左键拖动平移。选择左侧笔刷进入绘制，Alt 加左键取样。全景下第一次点击先放大，近景左键连刷。Esc 取消当前笔画。
3. 地表笔刷切到「仅看地表」，可修改资源下方的底色。「综合图层」查看上层资源、山河和道路。资源地按配置选择等级。山河会覆盖资源，资源不能覆盖山河。擦除按所选图层生效。关联城池、道路、山脉组等对象的地块限制上层绘制。
4. 画布有焦点时 Ctrl+Z 撤销整笔，Ctrl+Y 或 Ctrl+Shift+Z 重做。标题圆点表示有未保存修改。切换地图或关闭编辑器前会提示。
5. Ctrl+S 或「保存」首次自动创建副本，默认在 `%LOCALAPPDATA%/GodotLin/MapEdit/`，点「副本目录」可打开。Ctrl+Shift+S 或「另存为」选择一个新文件名。「打开副本」可重开当前项目对应的文件。

请把 `.bytes` 和同名 `.bytes.editor.json` 一起保留。后者记录配置目录，确保改名后仍使用正确赛季。保存前核对已存在的工作副本，发现外部修改请另存。只有当前会话创建的副本或插件默认目录内带有本工具标识的副本可以继续原位保存。项目主图默认受保护。工作副本不会自动发布到 client。

## 数据边界

- 读取 `ConfigData/Data` 下的主图。配置优先使用文件旁的元数据，其次查 `Config/SeasonScriptConfig.txt`，最后使用 `Common`。缺少有效地形表时只读。
- 根据 `Tiles` 的精灵引用及 `ArtImages`、`Images` 的元数据读取单图 PNG。缺少图块时用颜色提示。远景为颜色概览，近景显示可见六边格。
- 当前只编辑地表、资源地与普通山河。按原文件顺序保留 47 字节地块中的其他字段及后续对象表。分州合并、道路与城建编辑、山脉组重算和客户端、服务端导出尚未实现。
- 大图读写和校验在编辑器主线程完成，期间可能短暂停顿。接入生产前用原项目的 Unity 工具核对副本。

## 验证

```text
just test-map-edit
just test-map-edit-data D:/projects/client
```

第一条启动真实无窗口编辑器，使用合成地图验证笔刷、回读、故障保护和 UI 信号。第二条额外读取本地项目主图，使用 `Map_World_02` 与 `Map_World_3001` 做跨格编辑和保存回归。校验报告位于 `bin/map-edit/test-map-edit*.log`。测试只写入主工作区的 bin，成功后清理本次临时副本。
