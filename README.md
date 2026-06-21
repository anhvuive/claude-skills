# claude-skills

Marketplace skill cá nhân cho Claude Code — dùng được cho mọi project, đồng bộ giữa PC và Mac.

> Repo này **public**: ai biết link đều cài được. KHÔNG để token / API key / thông tin riêng tư trong bất kỳ skill nào.

## Cấu trúc

```
claude-skills/
├── .claude-plugin/
│   └── marketplace.json            # registry liet ke plugin
├── plugins/
│   └── unity-toolkit/
│       ├── .claude-plugin/plugin.json
│       ├── skills/
│       │   └── unity-ui-scaffold/SKILL.md
│       └── README.md
└── .github/workflows/validate.yml  # CI: validate JSON + frontmatter
```

## Cài đặt (mỗi máy làm 1 lần)

Trong Claude Code:

```
/plugin marketplace add anhvuive/claude-skills
/plugin install unity-toolkit@anhvuive-skills
```

Cập nhật sau khi push thay đổi:

```
/plugin marketplace update
```

## Auto-install theo project (tùy chọn)

Thêm vào `.claude/settings.json` của project để Claude Code tự nhắc cài khi trust folder:

```json
{
  "extraKnownMarketplaces": {
    "anhvuive-skills": {
      "source": { "source": "github", "repo": "anhvuive/claude-skills" }
    }
  },
  "enabledPlugins": {
    "unity-toolkit@anhvuive-skills": true
  }
}
```

## Cách dùng skill

- **Tự động**: Claude load skill khi task khớp `description` trong SKILL.md.
- **Thủ công**: gõ `/unity-toolkit:unity-ui-scaffold`.

## Thêm plugin / skill mới

1. Tạo `plugins/<ten-plugin>/.claude-plugin/plugin.json`.
2. Thêm skill vào `plugins/<ten-plugin>/skills/<ten-skill>/SKILL.md` (cần frontmatter `name` + `description`).
3. Khai báo plugin trong `.claude-plugin/marketplace.json` (`"source": "./plugins/<ten-plugin>"`).
4. `git push` → trên máy khác chạy `/plugin marketplace update`.

## Roadmap skill (gợi ý)

- [ ] `unity-toolkit / unity-gameplay-scaffold` — chuyển skill đang có vào đây
- [ ] `unity-toolkit / mcp-tool-scaffold` — chuyển skill đang có vào đây
- [ ] `web-toolkit` — skill cho Next.js / PixiJS workflow
- [ ] `automation-toolkit` — skill cho tooling / pipeline
