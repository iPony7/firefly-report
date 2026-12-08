# 飞书群分享指南｜firefly 竞品情报 2026-12-07

## 先说明效果差异

截图里的「封面 + 🎉 本期亮点事件 3×3 卡片」是**一张图片/海报**，不是飞书普通链接预览。
普通链接预览只会显示：封面缩略图 + 标题 + 描述 + 链接，不会把 9 张事件卡全部展开。

想要群里看到截图效果，推荐 **图片 + 链接**；想要可点击卡片，用飞书机器人交互卡片。

---

## 方案 A：图片 + 链接（最接近截图，推荐）

1. 下载分享海报：
   https://iPony7.github.io/firefly-report/assets/share-2026-12-07.png
2. 打开飞书群 → 点 `+` → 选择「图片」，发送这张海报。
3. 在图片下方粘贴下面这段文字（飞书会自动识别链接）：

```text
firefly 竞品情报｜2026-11-30 — 12-06
价格下压、欧洲新进入者与泰国本地化
12 条事件 · 10 A · 2 B · 无 S 级

完整报告：https://iPony7.github.io/firefly-report/firefly-competitive-2026-12-07.html
往期报告：https://iPony7.github.io/firefly-report/reports/index.html
```

飞书会把图片完整展开，同事点链接进入可交互的完整报告。

---

## 方案 B：只发链接（飞书自动预览）

直接粘贴：

```text
https://iPony7.github.io/firefly-report/firefly-competitive-2026-12-07.html
```

页面已加 Open Graph 标签，飞书会抓取：
- 标题：firefly 竞品情报｜2026-11-30 至 12-06
- 描述：价格下压、欧洲新进入者与泰国本地化……
- 封面：https://iPony7.github.io/firefly-report/assets/cover-2026-12-07.png

注意：飞书会缓存预览；如果封面没更新，在链接后加 `?v=2` 或等几分钟再试。

---

## 方案 C：飞书机器人交互卡片（可点击按钮）

适合自动推送。需要先上传封面图到飞书，拿到 `image_key`，再发送 interactive card。

封面图：
https://iPony7.github.io/firefly-report/assets/cover-2026-12-07.png

卡片 JSON 模板（把 `img_xxx` 换成上传后的 image_key）：

```json
{
  "config": { "wide_screen_mode": true },
  "header": {
    "template": "blue",
    "title": { "tag": "plain_text", "content": "firefly 竞品情报｜2026-12-07" }
  },
  "elements": [
    {
      "tag": "img",
      "img_key": "img_xxx",
      "alt": { "tag": "plain_text", "content": "firefly 竞品情报封面" }
    },
    {
      "tag": "div",
      "text": {
        "tag": "lark_md",
        "content": "**价格下压、欧洲新进入者与泰国本地化**\n12 条事件 · 10 A · 2 B · 无 S 级"
      }
    },
    {
      "tag": "action",
      "actions": [
        {
          "tag": "button",
          "text": { "tag": "plain_text", "content": "查看完整报告" },
          "type": "primary",
          "url": "https://iPony7.github.io/firefly-report/firefly-competitive-2026-12-07.html"
        }
      ]
    }
  ]
}
```

上传封面接口（示例）：

```bash
curl -X POST "https://open.feishu.cn/open-apis/im/v1/images" \
  -H "Authorization: Bearer <tenant_access_token>" \
  -F "image_type=message" \
  -F "image=@cover-2026-12-07.png"
```

返回的 `data.image_key` 填入卡片 JSON。机器人发送消息接口：

```bash
curl -X POST "https://open.feishu.cn/open-apis/im/v1/messages?receive_id_type=chat_id" \
  -H "Authorization: Bearer <tenant_access_token>" \
  -H "Content-Type: application/json" \
  -d '{"receive_id":"<chat_id>","msg_type":"interactive","content":"<卡片JSON字符串>"}'
```

如果希望我直接发到某个群，需要提供群 `chat_id` 并确认发送内容；默认不自动外发。

---

## 建议

- **群公告/周报推送**：方案 A（海报 + 链接），视觉最完整。
- **日常快速分享**：方案 B（只贴链接），让飞书生成预览。
- **自动化/机器人**：方案 C，需要 `image_key` 和 `chat_id`。

内部资料，请勿外传。
