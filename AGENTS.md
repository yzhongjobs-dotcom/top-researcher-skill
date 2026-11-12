# top-researcher-skill 仓库维护

本仓库维护跨项目的科研经验。按当前任务查阅 [SKILL.md](SKILL.md) 和相关工作指导或案例。历史开发计划见 [PLAN.md](PLAN.md)。具体项目的研究方案、实验数据和代码留在各自项目。

## 证据与维护

- 核对论文判断时以原文为准，给出可回查的页码、公式或图号。分别标明原文与逆向推断，注明样本的适用条件和已知反例。短引遵守版权要求，PDF 放在约定的来源目录。
- 修改研究原则时先检查相关工作指导和参考入口的读法，保留原论文的画像、编号和证据。留出检验材料在相应检验开始前保持隔离。
- 按 2026-10-29 用户决定，Codex CLI 停用至用户恢复。用中文汇报主要判断、实际改动、验证结果和剩余限制。Windows 上用 `python -X utf8`。

## GitHub 同步

用户已授权将核验后的修改同步到 `https://github.com/yzhongjobs-dotcom/top-researcher-skill`。Windows 上运行：

```powershell
powershell.exe -NoProfile -ExecutionPolicy Bypass -File .\sync.ps1 -Message "research: <具体内容与目的>"
```

同步后核对远端提交及本地状态。推送失败时保留本地提交并报告原因。禁止强制推送、改写已发布历史或提交凭据。
