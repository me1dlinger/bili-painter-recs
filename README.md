> 本仓库收录 B 站视频 [BV15cxq6tEFW](https://www.bilibili.com/video/BV15cxq6tEFW) 评论区的画师推荐统计。评论为公开原文，含口语化内容。

# B站评论区画师推荐分析

从该视频评论区抽取画师与作品推荐，去重、结构化，生成可检索的分析网页。

![页面截图](web/shots/screenshot_1.png)

## 数据

- 在线：https://me1dlinger.github.io/bili-painter-recs/
- 本地：`cd web && node server.js 8787`，访问 `http://<本机IP>:8787`

页面左侧为画师列表，右侧为详情；下方是作品表、评论分类与口径说明。点击画师名复制该名字，「复制全部画师名」输出当前筛选结果。支持深色模式、移动端与键盘操作（`/` 搜索、`↑` `↓` 选择、`Enter` 复制）。

## 文件

```
store/                数据
  comments.json       评论原文：rpid/user/content/like/rcount/ctime/isSub/root/pictures
  mentions.json       画师提及记录，按评论去重
  config.json         别名归一表、低置信名单、作品表、手写标注
  state.json          上次抓取状态
scripts/
  fetch.py            抓取评论：一级两通道并集，楼中楼逐楼翻页，按 rpid 合并
  make_input.py       生成复核入参 review_input.json
  merge_review.py     合并复核结果（删占位/追加提及/别名回写/清队列）
  build.py            重建 artists_raw.json / data.json / comments.json / 画师推荐榜.md / .csv
  ai_prompt.md        复核规则与字段说明
  publish.sh          同步 docs/ 并推送 GitHub
web/
  server.js           静态服务 + /api/data
  public/index.html   单页前端
data.json             网页数据（画师、作品、统计）
comments.json         评论原文（页面异步加载）
画师推荐榜.md / .csv   结构化榜单
```

## 更新方式

依赖 Python 与 bilibili_api。

```bash
python scripts/fetch.py          # 抓取新评论
python scripts/make_input.py     # 生成复核入参
# 按 scripts/ai_prompt.md 填写 store/review.json
python scripts/merge_review.py   # 合并复核结果并重建数据
sh scripts/publish.sh            # 发布
```

复核阶段只需填写 `store/review.json` 的分类、画师、作品与提及字段，其余合并与写文件由脚本完成。

抓取以 `rpid` 为唯一键：已存在的评论只更新点赞与回复数，新评论先按已知画师名与别名自动匹配，未命中的进入复核队列。

## 分类口径

| 分类 | 含义 |
| --- | --- |
| 画师推荐 | 评论点名了画师（日文名 / 中文名 / 罗马音 / 昵称） |
| 推荐作品（未点名） | 只报作品名或配图描述；楼中楼补出画师名的计入画师榜 |
| 求推荐 / 提问 | 求车牌、问作者名、求推荐 |
| 普通评论 | 感慨、玩梗、点评 |
| 无实质内容 | @某人、表情、单字、纯数字 |

同一画师的多种写法合并为一条；「提及次数」为评论中出现的次数，「推荐人数」为提到该画师的不同用户数。橙色圆点标记的名字疑似社团名或简称。

## 数据来源

一级评论走两条通道取并集，二级评论逐楼翻页：

| 通道 | 接口 | 特点 |
| --- | --- | --- |
| 懒加载 | `x/v2/reply/main` | 只返回热门评论池，会漏掉部分楼 |
| 分页 | `x/v2/reply`（pn） | 可翻到懒加载漏掉的楼 |

二级评论按声明条数翻到底，不设截断上限。
