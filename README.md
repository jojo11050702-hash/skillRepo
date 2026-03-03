# 🧩 Skill Repo — AI Agent 共用技能庫

可安裝至任何支援 `.agent/` 結構的專案（Pixiu Agent / Claude Code / Cursor / Antigravity）。

---

## 📦 可用 Skills

| Skill | 說明 | 版本 |
|-------|------|------|
| `modular-scanner` | 模組切割掃描器 — 自動識別領域邊界並生成模組 Skill，支援粒度控制 (coarse/standard/fine) | v1.1 |

## 🚀 安裝方式

### 方法 1：一鍵安裝（curl）

```bash
# 安裝 modular-scanner skill
curl -sSL https://raw.githubusercontent.com/jojo11050702-hash/skillRepo/main/skills/modular-scanner/modular-scanner.skill.md \
  -o .agent/skills/modular-scanner.skill.md

# 安裝配套 workflow
curl -sSL https://raw.githubusercontent.com/jojo11050702-hash/skillRepo/main/workflows/modular-scan.md \
  -o .agent/workflows/modular-scan.md
```

### 方法 2：手動複製

將 `skills/` 和 `workflows/` 下的檔案複製到目標專案的 `.agent/` 對應目錄。

## 📁 目錄結構

```
skillRepo/
├── README.md
├── skills/
│   └── modular-scanner/
│       └── modular-scanner.skill.md
└── workflows/
    └── modular-scan.md
```

## 📝 安裝後記得

1. 在目標專案的 `skill-trigger.shared.md` 加入對應觸發關鍵字（參考 skill 檔案底部的「觸發關鍵字」章節）
2. 在 `AGENTS.md` 的 skills 索引加入新 skill

## License

MIT
