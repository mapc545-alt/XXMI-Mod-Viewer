
# XXMI-Mod-Viewer
用于查看已安装的xxmi mod内置的具体切换键（swap key）和目录，不修改任何Mod目录内文件。

主要支持明日方舟：终末地、绝区零Mod的.ini文件内切换键查看，并为无预览图的Mod添加立绘。

<img width="1440" height="942" alt="image" src="https://github.com/user-attachments/assets/b6d6bb36-3386-4533-b668-2773f4f5a84a" />

内置立绘与手动指定角色
----------------------
  * 没有本地预览图的 MOD 会自动使用对应角色的内置立绘作为封面
  * 内置范围：《明日方舟：终末地》36 位、《绝区零》65 位（含最新角色）。
  * 识别不出角色的 MOD：打开详情 → 点「指定角色」→ 搜索或点选角色即可。

使用说明
============================

这是什么
--------
一个只读的 MOD 信息查看器。双击「XXMI Mod Viewer.exe」即可运行，程序会自动找到
XXMI Launcher 安装目录以及各游戏（GIMI / SRMI / ZZMI / WWMI / HIMI / EFMI 等）
的 Mods 目录，然后以卡片方式展示你已经安装的 MOD。

严格只读
--------
本程序不会改动游戏或 MOD 目录中的任何文件：
  * 不启用 / 禁用 MOD，不删除、不安装、不重命名任何 MOD；
  * 不修改任何 .ini、d3dx.ini、d3dx_user.ini 或游戏配置；
  * 不注入、不 hook、不监控游戏进程，没有游戏内 Overlay 和全局快捷键。

程序唯一的写入位置是：%LOCALAPPDATA%\XXMI Mod Viewer\
（扫描缓存、预览图缩略图、窗口设置；可随时删除，程序会重新生成。）

基本操作
--------
  * 左侧：切换游戏、按角色筛选、按分类筛选
  * 顶部：搜索（名称 / 作者 / 角色 / 文件夹名，Ctrl+F 聚焦）、按启用状态筛选、
          排序方式、手动刷新（F5）、设置
  * 卡片：点击查看详情（右侧抽屉或详情面板）
  * 详情：打开所在文件夹、复制路径、查看预览图、打开作者链接
  * Esc：关闭详情 / 清空搜索

识别规则
--------
  * 名称：优先 mod.ini 的 [ResourceModName]，其次 modname 侧文件、INI 注释、
    README、最后回退到文件夹名（不会因为缺少元数据而漏掉 MOD）。
  * 作者：优先 [ResourceModAuthor]，其次 INI 注释与 README。
  * 角色 / 分类：根据文件夹名、命名空间与 INI 文件名推断（可自行扩展
    %LOCALAPPDATA%\XXMI Mod Viewer\characters.json）。
  * 启用 / 禁用：沿用 3DMigoto 约定 —— 文件夹或 INI 名以 DISABLED 开头、
    或全部 INI 都被改名，即判定为已禁用（只做展示，不提供开关）。

找不到安装目录时
----------------
点击「重新选择目录」，选择下列任意一个都可以：
  * XXMI Launcher 根目录（含 XXMI Launcher Config.json）
  * 某个注入器目录（如 C:\xxmi\EFMI）
  * Mods 目录（如 C:\xxmi\EFMI\Mods）

也可以带参数启动：XXMI Mod Viewer.exe --launcher "C:\xxmi"

卸载
----
直接删除本文件夹即可；如需彻底清理，再删除 %LOCALAPPDATA%\XXMI Mod Viewer。
