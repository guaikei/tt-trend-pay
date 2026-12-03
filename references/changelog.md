# 变更

## 1.0.0

- 首发 TikTok 按次付费技能：关键词搜索、博主作品、视频评论。
- X402：`POST /skillpay/invoke` + `GET /skillpay/tiktok/task`；单价 0.20 CNY。
- 条数对齐包月套餐：搜索 ≤30、作品 ≤30、评论 ≤40。
- action：`tt_search` / `tt_post` / `tt_comment`。
- 搜索 `sort` 0/1、`time` 0/1/7/30/90/180；作品 `sort` 0/1；无 duration、无 detail。
- `results` 三命令均为数组；过滤无 `aweme_id`/`cid` 占位。
- 字段表见 `fields.md`；空搜索可能表现为 `PENDING`。
