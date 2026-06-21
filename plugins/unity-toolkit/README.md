# unity-toolkit

Bộ skill scaffolding cho Unity, tối ưu mobile, theo conventions cá nhân.

## Skills hiện có

| Skill | Trigger | Mô tả |
|---|---|---|
| `unity-ui-scaffold` | Tạo/gen/refactor UI Unity, review code UI | UI ra dạng prefab + view code; chặn runtime UI-gen, UnityEvent Inspector, event leak, closure-in-loop |

Skill tự load khi Claude thấy task liên quan (dựa vào `description`), hoặc chạy tay bằng:

```
/unity-toolkit:unity-ui-scaffold
```

## Thêm skill mới

Tạo một thư mục con trong `skills/` chứa file `SKILL.md` có frontmatter:

```
skills/
└── ten-skill/
    └── SKILL.md
```

```markdown
---
name: ten-skill
description: Mô tả RÕ khi nào dùng — đây là thứ quyết định Claude tự load skill.
---

# Nội dung skill...
```

Gợi ý chuyển các skill đang có sang đây: `unity-gameplay-scaffold`, `mcp-tool-scaffold`
— mỗi cái một thư mục con dưới `skills/`.

## Bundle MCP (tùy chọn)

Thêm file `.mcp.json` ở thư mục plugin này để khi cài plugin là wire sẵn Unity MCP / Gemini CLI:

```json
{
  "mcpServers": {
    "unity": { "command": "...", "args": ["..."] }
  }
}
```
