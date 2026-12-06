# emby-checkin

一个 DSH / Agent Skill：把 **Telegram Emby 公益服机器人**的每日签到自动化，一次跑完所有 bot，只回一条结果摘要。

Emby 公益服账号靠每日签到续命，断一天就可能被回收。手动签到的痛点是 bot 分两种形态、图片挑战只有 30 秒、忘了就没了 —— 这个 skill 把「每天自动签、失败可复盘、不误操作」这几件事固定成规则。

## 安装

技能是单个 `SKILL.md`，放进任意 Agent 的 skills 目录即可。

**DSH：**

```powershell
$d = "$env:USERPROFILE\.dsh\skills\emby-checkin"
New-Item -ItemType Directory -Force -Path $d | Out-Null
Copy-Item .\SKILL.md "$d\SKILL.md" -Force
```

**Claude Code / 其他兼容 skills 约定的工具：** 复制到对应的 `skills/emby-checkin/SKILL.md`。

装好后在会话里说「帮我把这些 Emby bot 每天自动签到」即可触发。

## 覆盖的两类机器人

| 原型 | 操作 | 判定成功 |
|---|---|---|
| **菜单 bot** | 发 `/start` → 点菜单里的签到按钮 | 回复含成功字样 + 当天日期 |
| **图片挑战 bot** | 发 `/checkin` → 30 秒内从 4 个选项里选出图的主对象 | bot 回复积分/余额 |

公开示例（仅作形态参考，不含任何人的 bot 列表）：`@okemby_bot`、`@lilyembybot` 是菜单型，`@EmbyPublicBot` 是图片挑战型。

## 图片挑战的六条硬规则

这是整个 skill 里最决定成败的部分：

1. **30 秒窗口** —— 从图片到达起，下载、判断、点击全要在 30 秒内完成。用一次多模态调用直接出答案，禁止「先 OCR 再问模型」两段式。
2. **4 个选项全读完再选**，别抓第一个看起来像的。
3. **选项常常是近义词/形近词**，答案是图像的**主对象**，不是最抢眼的小物件。
4. **忽略图内文字和 logo** —— 那是给 bot 埋的陷阱，按实际画面判断。
5. **用按钮上的原样文本点击**，不改写、不"纠正"成你以为的同义词。
6. **快** —— 超时和选错等价：当天零分。

## 不越界

- 不退群、不删 bot、不改设置 —— 自动化只允许发消息和点按钮。
- 每 bot 每天一次签到、每张图每天一次选择；选错不重发 `/checkin`。
- Telegram Web 掉登录就停，不索要验证码/密码，不建议关两步验证。
- 不注册账号、不绕 Cloudflare、不处理付费续期。

## 无人值守的结构

新开浏览器任务会触发审批，签到就废了。正确做法是：

1. 开**一个**长驻浏览器任务（已登录 Telegram Web），用户只批一次，记下 `task_id`。
2. 每小时一次 keepalive，只确认会话还活着，不发消息不点按钮。
3. 定时任务本身**不直接驱动浏览器**（跨会话会报 "no window with that task_id"），只输出签到请求，由主 agent 转发到那个长驻任务。
4. 窗口真没了才报告需要用户重新批一次，不在重试里循环建新任务。

## 配置留在你自己的 workspace

skill 本体不含任何个人数据。以下项写进你自己的配置，不要提交到仓库：

```yaml
bots:                 # 每个 bot：handle / archetype(menu|image) / 步骤
checkin_time: "03:00"
long_lived_task_id: "<task-id>"
status_file: "daily_status.json"
language: "zh-CN"
```

`daily_status.json` 按「日期 × bot」记录成功/失败、奖励、余额、重试次数 —— 用来防重复签到和复盘选错的图，不要外发。

## License

MIT
