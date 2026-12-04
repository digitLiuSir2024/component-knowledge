# 会话组件快照

## 确认页面身份

- 从 `public/env_control.js` 提取 `systemCode`、`projectCode` 和业务服务配置。结合请求封装核对当前环境及 `interfaces[].address`，记录配置和调用位置。
- 从 `src/routes.tsx` 定位页面入口，核实知识服务使用的 `pagePath`。

## 页面登记

用 `list_legacy_records` 查询 `PAGE`，按 `system_code`、`project_code`、`page_path` 精确匹配。

- **已登记**：复用现有页面。
- **未登记**：核实名称和路径，获明确授权后用 `upsert_legacy_record` 登记 `PAGE`（`confirmWrite=true`，主键由服务端生成）。回读确认后继续。管理写入不可用时，记录待登记页面和原因。

[登记工具契约](contracts/knowledge-ingestion.md)

## 构建快照

逐页从 `src/pages/<PageName>/other/metadata/components.registry.json` 提取组件 ID、名称、源码位置和接口依赖线索。按实际装配填写 `assemblyParents`，直属页面填 `page`，共享组件可填多个父级。

从技能目录运行只读脚本。每次处理一页。

```sh
python3 build_registry_snapshot.py "$frontend_root" "$page_name" "$page_path"
```

脚本支持静态 JSON 对象、JSON 对象赋值及默认导出。检查输出的 `gaps`，用会话、配置、源码和 MCP 只读结果核实缺项。用 `--system-code`、`--project-code` 补录编码，用 `--verified` 按组件 ID 补录 `source` 或 `assemblyParents`。

每份 `registrySnapshot` 包含页面身份和已确认的组件。可选的 `apiDependencies` 用于附带接口线索。

```json
{
  "pageIdentity": {"systemCode": "S", "projectCode": "P", "pagePath": "/page.html"},
  "components": {
    "MetricsStrip": {
      "id": "MetricsStrip",
      "name": "核心指标总览",
      "source": "src/pages/Report/components/MetricsStrip/index.tsx",
      "assemblyParents": ["page"]
    }
  }
}
```

## 生成盘点范围

将有效的 `registrySnapshot` 传给 `knowledge_coverage_scope`，并原样写入 `coveragePlan.registrySnapshot`。整页用 `root=page`，子树用 `root=<组件 ID>`。
