---
name: wechat-rss
description: 把微信公众号文章 URL 添加到本地 WeWe RSS 订阅，并返回 RSS feed 地址。用户发来 mp.weixin.qq.com/s/ 链接时触发。
---

# WeChat RSS 订阅助手

## 触发条件

用户提供一个或多个微信公众号文章链接（格式：`https://mp.weixin.qq.com/s/XXXXX`），需要添加到 RSS 订阅。

## 配置

- WeWe RSS 地址：`http://localhost:4000`
- Auth Code：`123456`（如自定义，修改此处）

## 执行步骤

### 第一步：获取公众号信息

```bash
curl -s -X POST "http://localhost:4000/trpc/platform.getMpInfo" \
  -H "Content-Type: application/json" \
  -H "authorization: 123456" \
  -d '{"wxsLink":"<文章URL>"}'
```

从返回结果提取：`id`、`name`、`cover`、`intro`、`updateTime`

### 第二步：添加订阅

```bash
curl -s -X POST "http://localhost:4000/trpc/feed.add" \
  -H "Content-Type: application/json" \
  -H "authorization: 123456" \
  -d '{"id":"<id>","mpName":"<name>","mpCover":"<cover>","mpIntro":"<intro>","syncTime":3,"status":1,"updateTime":<updateTime>}'
```

### 第三步：返回结果

```
已添加订阅：<name>
RSS 地址：http://localhost:4000/feeds/<id>.atom
管理页面：http://localhost:4000/dash/feeds/<id>
```

## 错误处理

- WeWe RSS 未运行 → 提示：`docker start wewe-rss`
- 链接格式不对 → 告知用户需要 `https://mp.weixin.qq.com/s/` 开头的链接
- 已存在 → 告知"该公众号已在订阅列表中"，仍返回 RSS 地址
- "暂无可用读书账号" → 提示到 `http://localhost:4000/dash/accounts` 扫码登录微信读书
- Token 失效 → 提示重新扫码登录
- AggregateError → 自动重试一次，仍失败则提示稍后重试
