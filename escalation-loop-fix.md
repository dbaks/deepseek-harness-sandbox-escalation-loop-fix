# DeepSeek Harness 沙箱升级死循环修复

## 现象

部分模型端点会填满所有可选工具参数。当会话已经处于 `danger-full-access` 时仍发送 `sandbox_permissions: danger-full-access`，请求会因没有严格拓宽而失败，模型可能无限重复同一个调用。

## 根因

bash、pwsh 和 fs 工具只要挂载了受限执行器，就会在 schema 中广告升级字段，即使当前部署无法批准更宽模式。

## 修改

- 为 bash、pwsh、fs 工具配置新增 `enableEscalation`，默认值为 `true`。
- 关闭时从 schema 和工具描述中移除 `sandbox_permissions` 与 `justification`。
- 强行传入升级参数时以明确的“省略并重试”信息失败。
- 为共享 sandbox 升级错误增加恢复指引。
- 在全权 Web preset 中关闭升级广告。
- 更新针对性测试和包文档。

## 应用

```sh
git apply fix.patch
```

关闭的只是更宽权限重试能力，正常 sandbox 强制策略仍然有效。
