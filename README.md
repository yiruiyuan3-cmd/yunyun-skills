# yunyun-skills

分享可复用的 Codex 技能和工作流。

## [system-acceptance · 通用系统测试与验收](./system-acceptance/)

根据实际功能、角色和业务流程设计测试用例，执行回归测试，记录未覆盖的范围和上线风险。适用于网站、后台、客户端、接口和 AI 应用。

- [测试与上线验收规则](./system-acceptance/references/通用系统测试规则.md)介绍如何盘点功能、设计用例、核对结果和复测缺陷。
- [Excel 验收模板](./system-acceptance/assets/通用测试验收模板.xlsx)包含 13 类、68 条场景提示。每个版本复制一份使用，按实际业务补充用例。
- [技能入口](./system-acceptance/SKILL.md)定义 Codex 的执行流程和报告要求。

### 安装

在 Codex 中发送下面的指令。

```text
请用 $skill-installer 安装 https://github.com/yiruiyuan3-cmd/yunyun-skills/tree/main/system-acceptance
```

### 使用示例

```text
使用 $system-acceptance 为当前项目制定上线验收计划。先盘点功能、角色和高风险业务链，再按优先级列出测试数据、步骤和可独立验证的预期。本轮只设计用例。
```

```text
使用 $system-acceptance 在已授权的测试环境复测本次变更。记录可复现的问题和未测范围，给出上线建议。只使用测试数据，不触发真实付款或对外通知。
```

请勿将登录凭据、真实业务数据或未脱敏的测试证据提交到公开仓库。
