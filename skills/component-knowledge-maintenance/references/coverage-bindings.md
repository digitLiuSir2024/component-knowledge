# 会话组件快照

## 按前端项目结构取证

1. 静态读取前端根目录的 `public/env_control.js`，按实际字段和引用提取系统编码 `systemCode`、项目编码 `projectCode`，以及配置中已有的业务服务编码、地址与环境映射。结合所查环境和前端请求封装确认接口使用的服务，再按知识接口契约核对 `interfaces[].address` 所需的服务标识地址。保留配置字段与调用位置作为依据。
2. 按用户指定的页面或 URL，从 `src/routes.tsx` 核对实际加载的 `src/pages/<PageName>/index.tsx`，再读取该页面的 `other/metadata/components.registry.json`。梳理多个页面时逐页读取各自清单。知识服务的 `pagePath` 采用已核实的登记路径，只有证据表明登记路径与前端 URL 一致时才直接使用路由值。
3. 从每页清单提取组件 ID、名称、源码位置及已有的装配和接口依赖线索。ID、名称取实际登记字段，例如 `meta.id` 和 `title`。从页面和对应区块入口核对装配关系，按需跟踪 `components/<Section>/components/`、`components/common/`、`data/` 与 `other/state/` 中的相关引用。用实际装配填充 `assemblyParents`，直接由页面装配的组件填 `page`。组件 ID 在页面内使用，不同页面可以使用相同 ID。

配置或清单缺失、字段含义有歧义、登记与实现有冲突时，记录涉及的文件、字段和差异，再查当前会话、项目已有配置或清单、实际实现及可用的 MCP 只读证据。保留已核实的信息，身份仍无法唯一确定时说明缺口。清单缺失不等于页面没有组件。

## 构建快照

按页面建立以下结构。整页范围纳入已确认的全部组件，子树范围使用所在页快照并由 `root` 选出对应子树。

```json
{
  "pageIdentity": {"systemCode": "S", "projectCode": "P", "pagePath": "/page.html"},
  "components": {
    "MetricsStrip": {
      "id": "MetricsStrip",
      "name": "核心指标总览",
      "source": "src/MetricsStrip.tsx",
      "assemblyParents": ["page"]
    }
  }
}
```

`source` 是取证位置。工具只读取请求中的快照数据。`assemblyParents` 支持共享装配，`page` 是保留的页面根标识。接口线索可通过 `apiDependencies` 附带，实际契约沿源码和知识服务核对。

将快照传给 `knowledge_coverage_scope` 的 `registrySnapshot`，并原样放进 `coveragePlan.registrySnapshot`。coveragePlan 包含页面身份、范围和快照；`coverageDigest` 是该计划的 SHA-256 摘要。仅兼容旧调用：在未传 `registrySnapshot` 时必须显式设置 `KNOWLEDGE_PAGE_BINDINGS`，不再读取用户目录下的默认绑定文件。

知识读取和草稿提交依赖实现知识维护契约的服务，由 MCP 运行环境配置 `KNOWLEDGE_API_BASE`。
