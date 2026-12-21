# Output fields of the Amap (Gaode Map) Reviews Scraper

Generated from the dataset schema of the Actor. `a.b` is a nested field, `a[].b` is a field of every element in a list. Long examples are shortened.
Fields marked **personal** can identify a person, so they have no example here. Leave them out of your export if you don't need them.

| Field | Type | Description | Example |
|---|---|---|---|
| `page_id` | string | Place / POI ID | `B000A7BGMG` |
| `page_url` | string | Place URL | `https://www.amap.com/place/B000A7BGMG` |
| `review_id` | string | Review ID | **personal** |
| `review_time` | string | Review Time | `2026-12-20 23:42:21.520917+00:00` |
| `content` | string | Review Content | `感觉最近这两年也一直挺顺的，周六日的时候车不容易停，人也挺多的，雪后的雍和宫别有风情，很美，环境很好，终于来打卡了` |
| `score` | number | Review Score (star rating, 1-5) | `5` |
| `images` | array | Review Images | **personal** |
| `like_count` | number | Like Count | `0` |
| `view_count` | number | View Count | `0` |
| `reply_count` | number | Reply Count | `0` |
| `keywords` | array | Review Keyword Tags | `Live Shooting` |
| `reviewer_nickname` | string | Reviewer Nickname | **personal** |
| `reviewer_id` | string | Reviewer ID | **personal** |
| `reviewer_avatar` | string | Reviewer Avatar URL | **personal** |
| `reviewer_level` | string | Reviewer Level | **personal** |
