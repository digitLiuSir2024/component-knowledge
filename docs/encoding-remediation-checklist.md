# 编码统一整改清单

范围：组件知识维护链路，包括 MCP stdio、Python 辅助脚本、HTTP/JSON 与 MySQL JDBC。

## 整改项

| 编号 | 位置 | 问题 | 整改措施 | 状态 |
|---|---|---|---|---|
| ENC-01 | `skills/component-knowledge-maintenance/server.py` | stdin/stdout 依赖系统默认编码，GBK 环境下中文请求或响应损坏 | 显式设置 stdin/stdout/stderr 为 UTF-8，协议输出 strict、LF | 已完成 |
| ENC-02 | `extract_review_clues.py` | 多处 `read_text()` 使用默认编码；中文 JSON 输出依赖 stdout 编码 | 文件读取固定 UTF-8；stdout/stderr 固定 UTF-8 | 已完成 |
| ENC-03 | `check_draft_readback.py` | 请求/回读 JSON 使用默认编码；中文结果依赖 stdout 编码 | 文件读取固定 UTF-8；stdout/stderr 固定 UTF-8 | 已完成 |
| ENC-04 | `check_submission_baseline.py` | 计划/基准 JSON 使用默认编码；中文结果依赖 stdout 编码 | 文件读取固定 UTF-8；stdout/stderr 固定 UTF-8 | 已完成 |
| ENC-05 | `scripts/service-extraction-validation/verify.py` | MCP 子进程 `text=True` 使用默认编码；文件读取依赖默认编码 | 管道显式 UTF-8；文件读取固定 UTF-8；stdout/stderr 固定 UTF-8 | 已完成 |
| ENC-06 | `scripts/migrate-interaction-seed.py` | 中文计划输出依赖 stdout 编码 | stdout/stderr 固定 UTF-8 | 已完成 |
| ENC-07 | `coverage_check.py` | 摘要编码依赖 `encode()` 默认值 | 显式 `encode("utf-8")`，固定摘要口径 | 已完成 |
| ENC-08 | `src/main/resources/application.yml` | JDBC 使用 `utf8`，数据库表使用 `utf8mb4` | 本次保持现状，不纳入 `utf8mb4` 修改 | 未纳入 |
| ENC-09 | 宿主 `run_tool_batch` | 桥接源码不在当前仓库，管道编码未确认 | 宿主 stdin/stdout/stderr 固定 UTF-8；禁止按系统 locale 编解码 | 外部待确认 |

## 验证口径

- [x] GBK 环境下 MCP 中文请求、工具描述、中文错误信息完整往返。
- [x] ASCII locale 下辅助脚本可读取 UTF-8 中文 JSON。
- [x] 父进程按 UTF-8 读取 MCP 子进程输出，中文不损坏。
- [x] Python 编译与 MCP 契约检查通过。
- [ ] JDBC 配置与数据库表字符集一致：本次按确认保持 `utf8`，未纳入修改。

## 未完成项

- Maven 编译未通过：本机 `JAVA_HOME` 指向的 JDK 初始化失败，系统未检测到可用 JDK。编码相关 Python 与配置检查均已通过。
- 宿主 `run_tool_batch` 不在当前仓库，管道编码仍需在宿主侧确认。
- JDBC `utf8mb4` 整改经用户确认本次不纳入，`application.yml` 保持 `utf8`。
