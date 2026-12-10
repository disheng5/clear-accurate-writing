# Clear & Accurate Writing（清晰严谨的实务写作）

面向**技术与业务实务写作**（方案设计、工作汇报、进度同步、分析复盘、团队分享、说明文档）的 AI Agent Skill。

核心目标：**让读者以尽可能低的阅读成本准确理解事实、看清逻辑，并在需要时形成判断、采取行动。**

> **优先级**：先保证事实准确、语义完整，再理顺逻辑，最后精简文字。篇幅服从信息需要。

---

## 重点治理的 5 类问题

1. **绕弯铺垫与过程叙事**：删掉“回看上次问题”“修正了此前印象”等心路历程，标题和段首直给事实或结论。
2. **状态夸大与口径缺失**：严守确定性边界（“开发完成 ≠ 已上线”“计划完成 ≠ 确保完成”）；单位、分母、范围、比较条件随数据同行。
3. **局部共同点引导性归因**：两个对比对象存在多处差异时，禁止用“同底座”“同批次”“同配置”暗示单一原因，不把相关性写成因果。
4. **套话堆砌与形式主义分段**：砍掉无实际信息量的修饰词；一句话能说清的不拆多层标题；不为了凑齐模板而编造未提供的负责人、时间或目标。
5. **信息缺口硬编或连环反问**：局部事实缺失时直接成文，并用 `[待确认：具体缺口]` 显式标出，不擅自脑补，也不因细枝末节卡住不出稿。

---

## 效果对比

| 场景 | 改前 | 改后 |
| :--- | :--- | :--- |
| **去叙事铺垫 & 守住状态边界** | 回看上周讨论的报表导出超时问题，经过我们这两天进一步排查，修正了此前以为是数据库慢查询的初步印象，最终定位到大文件在内存里整块拼接导致 OOM。目前流式导出的代码改造已经开发完合入主干了，性能大幅提升，周四发版后就能确保解决线上超时问题。 | 报表导出超时的根因是大文件在内存整块拼接触发 OOM（已排除数据库慢查询）。流式导出改造已完成代码合入，计划周四发版 `[待确认：压测耗时与内存对比数据]`，发版后观察线上超时率变化。 |
| **带齐数据口径 & 拒绝引导归因** | 本周 A 策略（移动端首屏，12 万曝光，新召回阈值+重排）点击率做到 18.5%，显著优于同底座、同批上线的 B 策略（PC 端翻页，3.5 万曝光，旧召回阈值无重排，点击率 14.2%）。两者基于同一模型底座且同期上线，可见引入重排模块直接带来了 4.3 个百分点的显著增益，建议尽快全量推广重排模块。 | 本周点击率 A 策略为 18.5%（移动端首屏，12 万曝光），B 策略为 14.2%（PC 端翻页，3.5 万曝光）。两者虽同底座、同期上线，但流量入口、召回阈值与重排模块三处同时不同，不能将 4.3 个百分点的差异直接归因于重排模块。建议在同一流量入口与召回阈值下补做重排单变量对比，确认增益后再决定是否全量。 |
| **删套话冗余 & 保留限定条件** | 为了进一步赋能业务稳定性建设、筑牢系统高可用防线，我们针对近期缓存层暴露出的短板进行了系统性梳理，建议后续大力推进热点 Key 预热机制的落地；不过需要特别指出的是，该预热机制目前仅对大促前已知的商品详情页白名单生效，针对运行期临时出现的突发热点流量暂不具备拦截能力，后续还需补充限流降级手段。 | 建议在大促前落地热点 Key 预热，缓解缓存层压力。该机制仅覆盖大促前已知的商品详情页白名单，无法拦截运行期突发热点，突发流量仍需补充限流降级方案。 |

---

## 安装与使用

### 1. 一键安装（`skills` CLI）

```bash
npx skills add disheng5/clear-accurate-writing
```

### 2. Git 克隆安装（后续 `git pull` 即可更新）

```bash
# Claude Code
git clone https://github.com/disheng5/clear-accurate-writing.git ~/.claude/skills/clear-accurate-writing

# Codex
git clone https://github.com/disheng5/clear-accurate-writing.git ~/.codex/skills/clear-accurate-writing

# Antigravity
git clone https://github.com/disheng5/clear-accurate-writing.git ~/.gemini/config/skills/clear-accurate-writing

# 项目级共享（Cursor / Antigravity / Codex 通用）
git clone https://github.com/disheng5/clear-accurate-writing.git .agents/skills/clear-accurate-writing
```

### 3. 单文件直装（无需 Git / Node）

```bash
mkdir -p ~/.claude/skills/clear-accurate-writing && \
  curl -fsSL https://raw.githubusercontent.com/disheng5/clear-accurate-writing/main/SKILL.md \
  -o ~/.claude/skills/clear-accurate-writing/SKILL.md
```

### 4. 网页版大模型（ChatGPT / Claude / 豆包等）

直接复制 [`SKILL.md`](./SKILL.md) 中 `---` 下方的正文，粘贴至自定义指令（Custom Instructions）、Project Instructions 或对话开头的 System Prompt 即可。

---

## 适用边界

- **适用**：技术方案、架构/实验评审、周报/双周报、故障与项目复盘、数据分析结论、说明文档。
- **不适用**：文学创作、营销宣传文案、演讲感染力稿件或纯社交客套辞令。

## 相关项目

- [seek-truth-from-facts](https://github.com/disheng5/seek-truth-from-facts)：实事求是 — 基于矛盾分析、调查研究、持久战等框架的复杂问题分析与决策 Skill。

## License

[MIT](./LICENSE)
