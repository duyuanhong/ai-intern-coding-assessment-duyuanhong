# 提交指引

## 如何提交

1. Fork 本仓库到你的 GitHub 账号。
2. 在仓库内完成实现。
3. 将代码、文档和测试一起提交。
4. 向本仓库发起 Pull Request。
5. 在 Pull Request 描述中注明：
   - 完成的功能范围
   - 未完成的部分
   - 启动与测试方式
   - 演示视频或可运行的演示脚本

## 交付物清单

- [x] 源代码可在本地运行
- [x] 启动说明写入 `README.md`
- [x] 完成 `DESIGN.md`
- [x] 完成 `AI_USAGE.md`
- [x] 核心接口自动化测试
- [x] 可运行演示脚本 `scripts/demo.py`
- [ ] 将改动推送到候选人 fork，并向题目仓库发起 PR

## 演示要求

| 用时 | 操作 |
|---|---|
| 0:00–0:40 | 在仓库根目录运行 `python -m task_service`，访问 `http://127.0.0.1:8000/healthz`，说明只支持可信预置项目。 |
| 0:40–2:10 | 另开终端执行 `python scripts/demo.py`。演示脚本会单独启动临时实例：展示成功和故意失败的测试、运行中日志、取消、超时、ZIP 下载结果。 |
| 2:10–3:20 | 讲解排队、执行、进程及目录清理、终态与产物同时入库；区别任务失败、超时和用户取消。 |
| 3:20–4:20 | 运行 `python -m unittest discover -s tests -v`，重点指出真实 HTTP、真实派生进程、强杀服务后重启恢复。 |
| 4:20–5:00 | 对照 `AI_USAGE.md` 说明哪些部分由 AI 生成、哪些已经实际验证，说明预置来源不是安全沙箱。 |

PR 描述可概括为：「完成预置 Python 项目的 lint/test/build、并发队列、实时日志快照、取消/超时、产物下载和 SQLite 恢复。未开放用户上传、网络接入或不可信代码沙箱。启动 `python -m task_service`；测试 `python -m unittest discover -s tests -v`；演示 `python scripts/demo.py`。」
