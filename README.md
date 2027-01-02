# edu-quiz-hub｜教檢互動診斷前測（分科模組化）

一個專為教育學程與教師資格檢定（教檢）設計的**分科模組化選擇題練習網站**。透過 `data/manifest.json` 統一管理各科題庫清單，只要將符合格式的 JSON 題庫放進 `data/` 並登錄於 `manifest.json`，即可在網站上自動載入與切換科目練習。

## 目前收錄科目（v1.2.0）

| 科目代碼 | 科目名稱 | 徽章標籤 | 題庫檔案 |
| :--- | :--- | :--- | :--- |
| `PSY` | 教育心理學 | `PSY 心理` | `data/psychology.json` |
| `CUR` | 教學原理 | `CUR 教原` | `data/teaching-principles.json` |
| `SOC` | 教育社會學 | `SOC 教社` | `data/sociology.json`（130 組雙版本題目，共 260 道 V1／V2 題幹） |

## 專案結構

```text
edu-quiz-hub/
├── index.html                    # 互動診斷測驗主程式（單檔）
├── README.md                     # 專案說明與新增題庫流程
└── data/
    ├── manifest.json             # 科目清單與版本設定
    ├── psychology.json           # 教育心理學題庫
    ├── teaching-principles.json  # 教學原理題庫
    └── sociology.json            # 教育社會學題庫
```

## 如何新增新科目題庫

1. **準備題庫 JSON 檔**：命名為小寫英文（例如 `philosophy.json`），放進 `data/` 資料夾內。頂層為 JSON 陣列 `[...]`，每道題目包含以下欄位：

```json
{
  "id": "SOC-01",
  "subject": "SOC",
  "difficulty": "BASIC",
  "domain": "核心單元名稱",
  "concept": "考點概念",
  "twinPair": "SOC-01",
  "v1": {
    "stem": "第一版題幹",
    "correct": "正確選項",
    "distractors": ["誘答選項 1", "誘答選項 2", "誘答選項 3"]
  },
  "v2": {
    "stem": "第二版（變形／對照）題幹",
    "correct": "正確選項",
    "distractors": ["誘答選項 1", "誘答選項 2", "誘答選項 3"]
  },
  "explanation": "解析說明",
  "twinComparison": "V1 與 V2 考點對照",
  "examTrap": "常見陷阱提醒"
}
```

2. **更新 `data/manifest.json`**：在 `subjects` 陣列中新增該科目的設定物件，並視需要更新 `version` 版本號：

```json
{
  "id": "PHI",
  "label": "教育哲學",
  "badge": "PHI 教哲",
  "color": "sky",
  "path": "./data/philosophy.json"
}
```

3. **驗證並上架**：確認 JSON 語法合法、無重複 `id`、每版皆有 3 個 `distractors`，再用 **GitHub Desktop** 檢視差異、`Commit to main` 並 `Push origin` 更新至 GitHub Pages。

## GitHub Pages 部署與維護

- 進入儲存庫的 **Settings → Pages**，將 `Source` 設為 **Deploy from a branch**、`main` 分支／`/ (root)`。
- 建議 Repository 名稱維持全小寫英文與連字號（`edu-quiz-hub`），頁面標題與科目名稱則可保留中文顯示於 `index.html` 與 `data/manifest.json`。
- 推送前請留意不要將 `.DS_Store` 或暫存 `.zip` 壓縮檔加入版本控制。
