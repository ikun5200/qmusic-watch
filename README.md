# Q音手表 · Releases

320×385 安卓手表（Android 8.1）上的第三方 QQ 音乐客户端。**本仓库仅用于发布 APK 与版本说明，源码不公开。**

## 最新版本

- v1.5.10（versionCode 27）
- 主界面四页横滑：我的 / 首页 / 发现 / 收藏，默认进入首页
- 安装包：见 [Releases](../../releases/latest)
- 包名：`com.qmusic.watch`
- 最低系统：Android 8.1（API 27）

## 安装

1. 下载 `qmusic-watch-1.5.10.apk`。
2. 通过 adb 或手表文件管理器安装。
3. 打开 App → 我的 → 设置 → 音源设置，填写聆澜音源 API Key。
4. 我的 → 登录，用手机 QQ / 微信扫码。

## 功能

- 主界面：四页横滑（我的/首页/发现/收藏），暖调暗色 + 珊瑚主色，深色微染快捷卡，页面指示点在底部纯黑栏
- 首页：搜索、每日推荐、私人FM/新歌/新碟、排行榜、推荐歌单
- 发现：排行榜分类、找歌手/找专辑、歌单广场
- 我的：账号、我的歌单、最近播放、下载与离线、设置
- 收藏：我喜欢歌曲、播放全部、取消收藏；本地缓存完整收藏顺序，断网时仍按原顺序显示全部收藏并标注“已下载”，点播放自动按收藏顺序仅播放已下载歌曲
- 全列表批量选择下载：支持顶部「批量下载」与长按歌曲勾选；我的下载支持多选批量删除
- 播放器：封面取色渐变背景、左滑进歌词、5 档歌词字号、超长歌词自动换行、暂停浏览整首
- 后台保活：`SimpleCache` 后台异步初始化防启动超时、`startForeground` 提前到 `onCreate` 首行、ExoPlayer 音频缓冲限 10–20 秒/8MB、`START_STICKY` 真实恢复播放、黑屏 `onPause` 注销 UI 监听、冷启动自动续播、无超时唤醒锁每秒自检、音频焦点自控与看门狗、限长前缀预缓存
- 账号：QQ/微信扫码、自动续期（凭证字段合并保护）、播放历史上传
- 更新：GitHub 镜像加速下载，显示进度，安装后自动清理安装包

## 更新记录

### v1.5.10

收藏功能稳定性修复：
- **修复弱网下收藏列表/收藏操作超时失败**：`QqClient` CGI 请求总超时由 12 秒放宽到 25 秒并恢复 OkHttp 连接失败重试（此前 `retryOnConnectionFailure(false)` + 短超时在手表慢网/连接池失效时会让收藏相关请求直接失败）。
- **修复收藏状态被旧数据覆盖**：`FavoriteCache` 增加变更序列号与待同步收藏队列，磁盘/网络旧列表晚到时重放期间发生的收藏/取消收藏变更，不再出现“点了收藏又变回未收藏”。
- **修复收藏写接口假成功/误报失败**：`ContentApi.likeSong` 正确将 80092（已在收藏列表）视为目标状态已达成，服务端返回非 0 时抛出错误；`PlayerActivity` 与 `SongMenu` 校验 `likeSong` 返回值，不再未成功也提示“已收藏”。
- **错误提示与重试**：收藏页首次加载失败后重新进入/返回页面会自动重试（不再永久停留“加载失败”）；登录过期时明确提示「登录已过期，请到我的 → 设置重新登录」。

### v1.5.9

根据 v1.5.7 真机导出的诊断日志与 Android 8.1 源码逐毫秒定位“黑屏播一段时间后无声、无崩溃记录、点 App 是重新打开”的根因并修复：
- **根除进程启动超时强杀（关键修复）**：深入排查发现 `Media3 SimpleCache` 构造会在调用线程 `ConditionVariable.block()` 同步等待全盘扫描 + SQLite 索引恢复 + 写索引；我们在 `App.onCreate` 主线程同步调用了它，慢闪存或上次进程被杀后卡满 10 秒即触发 AMS `PROC_START_TIMEOUT`，系统直接 SIGKILL 进程（无 Java 崩溃记录）并移除服务待启动队列、**永久取消 `START_STICKY` 自动重启**——所以黑屏停播后点图标变成冷启动、且不会自动续播。现改为 `MediaCache` 专用后台线程异步初始化，主线程只读 volatile 引用，未就绪时自动降级直读上游流，绝不阻塞启动。
- **第一时间进入前台**：`PlaybackService.onCreate` 第一行即 `startForeground()`（先创建 Channel + 基础通知，`MediaSession` 就绪后再补 MediaStyle），杜绝 Android 8.1 前台服务 5 秒超时按后台 ANR 静默 SIGKILL 进程。
- **降低内存压力防 LMK**：ExoPlayer 音频缓冲限制为最短 10s / 最长 20s / 目标字节 8MB；关闭 ExoPlayer 内置 becomingNoisy 处理避免与自带接收器重复；`StatsStore` 脱离 `SharedPreferences`（避免黑屏 `activitySlept`/`onStop` 时 `QueuedWork.waitToFinish()` 在主线程等整份 SP 写盘 fsync），改为后台单线程原子写 `listen_stats.json` 并限制最多保留 300 首。
- **启动主线程减负**：`DownloadStore` 下载文件完整性校验移到后台；`PlaybackDiag` 的上次会话检测、日志尾部读取、版本号读取全部后台化；`PlaybackStateStore` 读文件加 512KB 保护；播放进度持久化使用独立线程，不再与网络历史上报抢线程（15 秒心跳落盘不被 8~12 秒网络超时拖延）。
- **黑屏零 UI 负载**：`PlayerActivity`、`MiniPlayer`、`QueueActivity` 改为 `onResume` 注册 / `onPause` 注销 `PlaybackBus`（手表黑屏通常只回调 `onPause` 不回调 `onStop`）；`PlayerActivity.render` 对文本、播放图标、时长、进度、错误提示全部判等去重，不再每秒无变化触发整树 measure/layout/draw。
- **自动续播兜底**：`MainActivity` 冷启动时若检测到上次仍是“希望播放”状态（非用户主动暂停）且当前服务未在播放，自动发 `ACTION_RESUME` 从上次进度续播；`onDestroy` 时持久化 `wantPlaying=true`（修复旧版 `onDestroy` 先把状态清 false 再保存导致 STICKY 恢复不自动续播的问题）。
- **诊断增强**：`onDestroy` 同步直接写诊断日志与会话标记（区分主动销毁与 SIGKILL 强杀）；播放心跳每 30 秒记录一次 Java 堆与系统可用内存水位（若再异常可据日志判断是否为 LMK）。
- 说明：本次排查确认日志里首次死亡发生在 21:04:55 歌曲正常播放途中（无异常回调，属外部强杀），而 21:05:00 由系统 STICKY 拉起的新进程只打出一行 `App 启动` 就在约 9.3 秒后消失，正是 `App.onCreate` 卡满 `PROC_START_TIMEOUT` 被系统 `start timeout` 强杀并取消服务重启所致；该日志由 v1.5.7 导出，建议升级 v1.5.9 验证。

### v1.5.8

二次深度代码审查后针对“黑屏停播 / 无崩溃记录 / 播放中断”进一步修复：
- **修复半截下载文件被当完整歌曲导致播到一半提前结束跳歌**：`downloadToFileResume` 严格校验实际接收字节数是否等于 Content-Length/Content-Range 总长度；收到 `206` 但缺少有效 `Content-Range` 起点时整体重写；接入 `CancelSignal` 按秒检查取消信号及时关闭 socket。
- **预缓存不再抢占当前播放与挤爆缓存**：`CacheWriter` 只预缓存下一首前 4MB（`DataSpec.length` 限长）；切歌/重解析一开始立即取消预缓存；统一 `cacheKey` 为实际音质键。
- **缓存淘汰彻底移出 `SimpleCache` 锁与播放读线程**：`SizeLimitedCacheEvictor` 回调只更新内存索引，文件删除与 SQLite 清理全部投递专用低优先级线程异步执行。
- **队列传递与主线程 IO 清理**：大队列改为同进程内存引用传递；本地歌词 QRC 解析移到后台；设置页存储统计与孤儿清理后台化；`index.json` 后台合并原子写；删除正在播放的本地歌曲时自动切在线源续播。
- **登录凭证刷新防覆盖与并发保护**：`refreshCredential` 加 `synchronized`；部分字段响应与旧凭证合并；设置页提示过期并提供重新扫码入口。
- **保活与看门狗细节补强**：瞬时焦点丢失超过 15 秒主动重新申请；后台 `Async` 任务与心跳异常全部兜底拦截；DNS 兜底客户端复用单例并正确抛 `UnknownHostException`。
- **诊断与崩溃日志加固**：会话标记 `AtomicFile` 原子写、日志超限 `.old` 轮转、崩溃日志追加保留。
- 说明：经核对 Android 官方文档，Service 的 `stopWithTask` 默认值本就是 `false`，显式声明作为双保险保留。

### v1.5.7

- 主线程历史上报改后台异步（消除后台 ANR 静默杀进程）、音频焦点服务自控、新增播放看门狗、`START_STICKY` 恢复播放、无超时唤醒锁自检、新增设置页「播放诊断日志」

### v1.5.6

- 修复离线播放收藏列表本地歌曲时播放页收藏心形按钮持续闪烁的问题

### v1.5.5

- 消除缓存淘汰器 AB-BA 死锁；加强后台保活与设置页电池优化入口；全音乐列表多选批量下载；收藏断网按序播放已下载歌曲

## 说明

- 播放地址仅来自聆澜音源，需自备 API Key。
- 应用内“检查更新”读取本仓库 Releases。
- 本项目为个人学习用途，与腾讯 QQ 音乐无关联；请尊重版权、支持正版。
