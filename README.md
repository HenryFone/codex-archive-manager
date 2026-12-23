# Codex Archive Manager

基于 Python 标准库的本地网页管理工具，绑定回环地址，用于管理 Windows Codex Desktop 会话的归档、取消归档与删除。历史实测仅覆盖 Windows 11 与 `26.924.x`，当前版本尚未复测。日常请优先使用正常客户端操作，切勿对运行中的会话执行操作。

A local web-based utility built on the Python standard library and bound to a loopback address for archiving, unarchiving, and deleting Windows Codex Desktop sessions. Historically tested only on Windows 11 and `26.924.x`; current versions have not been re-tested. Prefer the normal client whenever possible, and never operate on a running session.

## 界面预览

主界面（未归档）：

![主界面](docs/screenshots/01-overview.png)

已归档视图 —— 归档后可随时取消归档：

![已归档](docs/screenshots/02-archived.png)

> 截图里的会话名是演示数据（真实界面 + 假数据），不是任何人的真实会话。

## 适用范围与背景 / Scope & Background

本说明仅针对旧版 Windows 11 上的 Codex Desktop `26.924.x` 实测，未对后续新版复测，日常使用请优先选择官方客户端。图形界面归档失败不应与写锁混为一谈：公开议题 `openai/codex#48367` 记录的是未登录状态下在归档请求发起前即失败的情形（已关闭，但并不证明已全面修复）；而 `openai/codex#49116` 下作者的公开更正评论 `5929852350` 指向 CLI 会话写锁问题，并不等同于 GUI 前置失败。

This scope applies only to Codex Desktop `26.924.x` tested on older Windows 11 builds; newer versions have not been re-tested, and the official client should be preferred. GUI archive failures should not be conflated with write locks: public issue `openai/codex#48367` tracked pre-archive failures when not signed in (closed, though that does not prove a comprehensive fix), whereas the author's public correction comment `5929852350` under `openai/codex#49116` concerns CLI session write locks rather than GUI pre-archive failures.

## Features

- **Web UI 浏览与搜索 / Web UI Browsing & Search**: 支持按 Active / Archived / All 分类浏览会话；搜索仅匹配标题、工作目录与会话 ID，不检索消息正文。 / Browse sessions by Active / Archived / All; search matches title, working directory, and session ID only, not message bodies.
- Archive · Unarchive · Delete · Export to Markdown · Open in a new terminal
- Lock status per session (free / held / zombie / busy) with one-click "park & archive"
- Delete always keeps a snapshot under `backup\deleted\`
- Closes itself: shut the browser tab and the background process exits ~10s later
- Optional `lock_guard.py` checks on a 15-second default interval under its own rules (differing from UI batch scope), stores cleanup backups in `backup/locks/`, and acts without per-item confirmation—its idle check is not an absolute guarantee.

## Requirements

- Windows 10/11 (macOS/Linux: the Python core should work, but it is **untested**)
- Python 3.8+
- Codex Desktop installed (`codex.exe` is located automatically)

## Quick start

```bat
:: 1. double-click (no console window)
启动归档管理器.bat

:: or run it manually
python codex_archive_manager_gui.py
```

Your browser opens `http://127.0.0.1:8765/` (auto-falls back to 8766, 8767… if busy).
Close the tab when you're done — the backend exits by itself.

Optional background watchdog:

```bat
启动归档解锁守护.bat   :: start, every 15s
停止归档解锁守护.bat   :: stop
```

Command line:

```bat
python codex_archive_manager_gui.py --check   :: self-test, prints session counts
python codex_archive_manager_gui.py --port 9000
python codex_archive_manager_gui.py --no-watchdog   :: keep running with no browser open
```

## Protect a session from automation

By default no session is protected. To make sure the tools never touch the chats you
are actively using, list their IDs:

```bat
set CODEX_ARCHIVE_PROTECTED=<thread-id-1>,<thread-id-2>
```

Protected sessions show a purple dot and are excluded from every automatic action.

## Optional: read-only session viewer button

The UI has a "Session viewer" button that can launch a third-party read-only viewer.
Point it at the executable (or leave it unset — the button then just shows a hint):

```bat
set "SESSIONS_VIEWER_PATH=<path-to-your-sessions-viewer.exe>"
```

## Safety notes

- Everything stays local: `127.0.0.1` only, no network calls, no telemetry.
- `.coordination.lock` is never touched. Busy sessions are never parked automatically.
- **Two manual paths**: No status guarantees a task has truly finished, and a single `zombie` is only inferred from logs and idle time. For an occupied write lock (`HELD`), use "仍要归档" only after confirming the task has finished and will not write again: it backs up the lock to `backup/`, temporarily moves it aside (leaving only an empty marker if reading fails), and runs the official CLI without closing the window itself; on success it does not restore the old lock (never restore manually), and on failure it attempts to restore it, though a time gap between checking for a new lock and restoring means concurrent writes risk overwriting a new lock. For an unowned residual lock after confirming completion, "清理残留锁并归档" backs up and deletes the residual lock before calling the official CLI.
- **Backup locations**: GUI write-lock backups are stored in `backup/` next to the script, and optional `lock_guard.py` cleanup backups are saved in `backup/locks/`. Users should still create their own backups beforehand.
- **Batch & filter risks**: Top stats and batch actions target `unlockable` items (including inferred `zombie`, `stale` with unknown state, and `orphan` with missing session files), which does not guarantee all sessions have finished. "一键清理残留锁" has no confirmation and its scope can include archived sessions; batch "清理残留锁并归档" skips archived and protected sessions. Scope is not limited by current filters or lists—cancel if unsure.
- **两条手动路径**：没有任何状态能保证任务真的结束，单个 `zombie` 也仅按记录和静置时间推断。写锁被占用（`HELD`）时，仅在确认任务已结束且不再写入后才考虑「仍要归档」：程序会备份并暂移写锁（读不了锁时仅留空标记），再调用官方 CLI（程序本身不主动关窗）；成功不放回旧锁（切勿手工放回），失败会尝试恢复，但检查新锁与恢复之间存在时间差，并发写入时有覆盖新锁的风险。确认任务已结束且无进程占用的残留锁，应走「清理残留锁并归档」，先备份并删除残留锁再调用官方 CLI。
- **备份位置**：GUI 写锁备份位于脚本旁的 `backup/` 目录，可选 `lock_guard.py` 的清理备份位于 `backup/locks/`；仍建议用户操作前先自行备份。
- **批量与筛选风险**：顶部统计与批量操作针对 `unlockable`（含推断的 `zombie`、状态不明的 `stale` 与会话文件缺失的 `orphan`），不保证所有会话均已结束。「一键清理残留锁」无二次确认且范围可含已归档会话；批量「清理残留锁并归档」会跳过已归档和受保护会话。实际作用范围不受当前筛选或列表影响，有任何不确定请取消。

## FAQ（常见问题）

| Symptom / 现象 | What to do / 怎么办 |
| --- | --- |
| 侧边栏归档失败怎么办？<br>What if sidebar archiving fails? | 请优先使用正常客户端并先诊断具体原因，不要将所有归档故障都归因于写锁；只有在确认会话已空闲且确定属于写锁阻塞时，再考虑使用本工具。<br>Prefer the normal client and diagnose the cause first rather than assuming every archive failure is a write lock; only consider this tool after confirming the session is idle and the failure is caused by a write lock. |
| `os error 32` / `failed to open thread writer lock`<br>报 `os error 32` / `failed to open thread writer lock` | Expected — that's the bug this tool works around<br>属于预期内，正是本工具要绕开的那个 bug |
| Web page won't open<br>网页打不开 | Port busy? It auto-switches; check `logs\manager_gui.log`<br>端口被占？会自动换端口；可看 `logs\manager_gui.log` |
| I want to undo an archive<br>想取消归档 | Open the "Archived" tab → Unarchive<br>打开「已归档」页→ 取消归档 |
| Page flickers once in a while<br>页面偶尔闪一下 | Normal — it re-renders every 20s only when data actually changed<br>正常：只有数据真变了才会每 20 秒重刷一次 |
| How does a single `zombie` differ from batch `unlockable` candidates, and does cleanup confirm?<br>单个 `zombie` 与批量候选有何区别，清理前是否有确认？ | A single `zombie` requires no process, `task_complete` or `turn_aborted` as the latest key event, and ≥120s idle for both lock and session. Batch `unlockable` also includes `stale` (idle, unknown state) and `orphan` (missing session file), so not all candidates are confirmed finished. "一键清理残留锁" has no confirmation and can affect archived sessions.<br>单个 `zombie` 要求无进程占用、最近关键事件为 `task_complete` 或 `turn_aborted` 且锁与会话均静置至少 120 秒；批量 `unlockable` 还可能包含状态未知的 `stale` 与文件缺失的 `orphan`，并非都确认结束。「一键清理残留锁」没有二次确认且范围可含已归档会话。 |
| `BUSY` | 界面不提供清理锁或强制按钮，但仍可能显示普通归档按钮；日志最后关键事件为 `task_started`，表示任务可能仍在运行或已异常中断，等待 120 秒也不保证可操作，请勿处理仍在运行中的任务。<br>No clear-lock or force button is shown, though the regular Archive button may still appear; the latest key event is `task_started`, meaning the task may still be running or interrupted abnormally, and waiting 120 seconds does not guarantee it can be acted on—do not touch tasks that are still running. |
| When should I avoid "仍要归档" on a `HELD` lock, and what is the restore risk?<br>写锁被占用时何时不应点「仍要归档」，失败恢复有何风险？ | Do not use it unless you have manually confirmed the task has finished and will not write again (no status guarantees completion). The tool backs up the lock to `backup/`, temporarily moves it aside (leaving only an empty marker if reading fails), and runs the official CLI without closing the window itself. On success it does not restore the old lock; on failure it tries to restore it, but a race window between checking for a new lock and restoring means concurrent writes risk overwriting a new lock.<br>若未人工确认对应任务已结束且不会继续写入，请勿操作（没有任何状态能保证任务真的结束）。程序会先在 `backup/` 备份并暂移写锁（读不了锁时仅留空标记），再调用官方 CLI（不会主动关窗）；成功不放回旧锁，失败尝试恢复，但因检查新锁与恢复存在时间差，并发写入时有覆盖新锁的风险，无法保证不覆盖。 |
| Can it touch a chat I am using right now?<br>它会动我正在用的对话吗？ | Not if you list its ID in `CODEX_ARCHIVE_PROTECTED`; protected chats show a purple dot and are skipped by every automatic action<br>把会话 ID 加进 `CODEX_ARCHIVE_PROTECTED` 就不会；受保护的会话显示紫点，所有自动动作都会跳过它 |
| Where do exports and deleted-session snapshots go?<br>导出文件和删除快照在哪？ | `exports\` and `backup\deleted\` next to the script; the "Open folder" buttons jump straight there<br>就在脚本旁边的 `exports\` 和 `backup\deleted\`；点界面上的「导出文件夹」直接跳过去 |
| Does the tool or `lock_guard.py` touch `.coordination.lock`?<br>工具或 `lock_guard.py` 会处理 `.coordination.lock` 吗？ | No. Neither the GUI tool nor the optional `lock_guard.py` guard handles, moves, or deletes `.coordination.lock`.<br>不会。GUI 工具与可选守护脚本 `lock_guard.py` 均不处理、不移动也不删除 `.coordination.lock`。 |
| The window opened on 8766, not 8765<br>窗口开在 8766 而不是 8765 | The port was busy, so it auto-shifted. Use `--port 9000` if you want a fixed one<br>端口被占会自动往后移。想固定端口就用 `--port 9000` |

## Files

```
codex_archive_manager_gui.py   web UI + archive engine (stdlib only)
lock_guard.py                  optional background lock watchdog
webui/index.html               the UI (no build step)
启动归档管理器.bat / 启动归档解锁守护.bat / 停止归档解锁守护.bat
```

## Disclaimer

本工具为非官方第三方辅助工具，历史实测仅覆盖旧版 `26.924.x`。通过备份并暂移写锁进行处理的做法并非稳定接口，使用前请先自行做好数据备份，严禁在任务运行中执行操作，且不保证适用于后续新版客户端。

This is an unofficial third-party utility historically tested only on the legacy `26.924.x` release. Backing up and temporarily moving the write lock aside is not a stable interface; back up your own data first, never operate while a task is running, and compatibility with newer versions is not guaranteed.

---

## 中文说明

本工具仅在旧版 Windows 11 与 Codex Desktop 26.924.x 实测，新版未复测，优先用官方客户端。手动归档前请自行确认空闲：HELD 仍要归档暂移写锁再调 CLI，残留锁清理先备份删除再调 CLI，详细规则请参见上文。

**使用**：双击 `启动归档管理器.bat`（无黑框），浏览器自动打开；用完关掉网页，
后台约 10 秒后自动退出。可选的后台守护用 `启动归档解锁守护.bat` 启动，
可选的 `lock_guard.py` 默认每 15 秒按独立规则检查并将清理备份存至 `backup/locks/`，执行时不逐次征求确认，其空闲判定不能作为绝对保证。

**保护名单**：默认不保护任何会话；用环境变量 `CODEX_ARCHIVE_PROTECTED="会话ID1,会话ID2"`
把你正在用的对话加进去，它们将不参与任何自动操作。