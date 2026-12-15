# 我如何在工作中使用 AI

> 依工作類型選模型與分工：複雜、需要判斷的事用旗艦模型，固定、明確的事用便宜模型。
> 模型名稱以當下實際使用為準，會隨版本更迭。

## 1. 開發 feature

- 主要協調者：GPT Sol 或 Claude Opus。
- 協調者負責拆解任務，並指定可派工的 sub agent：GPT Luna、GPT Terra、Claude Sonnet、Claude Haiku。
- 分派的是範圍明確的工作（查程式碼、改單一模組、補測試等），整體設計與整合由協調者把關。

## 2. 自己 code review

- 交叉審查：GPT 寫的給 Claude 審，Claude 寫的給 GPT 審。
- 原因：不同家模型的盲點不同，同一個模型審自己寫的東西容易看不出問題。

## 3. Review 他人 PR

流程不是讓 AI 直接寫 review 留言：

1. 請 GPT Sol 或 Claude Opus 審查，只列出發現的問題。
2. 我人工確認每一點，有疑問再追問。
3. 人工過濾，丟掉不成立或不重要的。
4. 請 AI 把留下的內容改寫成像人話的草稿。
5. 我自己填進 review。

原因：一大堆 AI review message 貼上去，PR owner 讀起來很累。經過人工確認與過濾、再用自然語氣寫出來的 review，比較容易被理解。

## 4. 固定、明確的輔助工作

查公司文件、整理會議重點、查詢 logs 這類範圍明確的工作，用便宜但品質不差的模型：

- GPT Luna
- Claude Haiku
- DeepSeek Flash
- GLM Flash

## 5. 輔助 operation

使用 Hermes Agent 處理一部分輔助 operation 的工作，架構見 [hermes-agent.md](hermes-agent.md)。

## 6. 使用過的工具

CLI：

- Claude Code（Claude CLI）
- Codex CLI
- OpenCode CLI

瀏覽器擴充功能：

- Claude in Chrome（Claude 的 Chrome extension）
