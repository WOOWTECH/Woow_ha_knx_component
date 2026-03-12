# Woow KNX Setup Guide

[English](#english) | [繁體中文](#繁體中文)

---

## English

A custom Home Assistant integration that provides a sidebar panel with a step-by-step KNX configuration guide and a **built-in YAML file editor** — no additional add-ons required.

### Features

- **Sidebar Panel** — Dedicated KNX setup guide accessible from the HA sidebar
- **Built-in YAML Editor** — Browse, edit, and save any configuration file directly in the browser
  - File dropdown with auto-populated file list
  - Real-time WebSocket connection to Home Assistant
  - Atomic file writes (temp file + rename) to prevent corruption
  - Font size controls (A+ / A-) with localStorage persistence
  - Keyboard shortcuts: `Ctrl+S` to save, `Tab` inserts 2 spaces
  - Unsaved changes protection (browser beforeunload warning)
  - Supports YAML, JSON, Python, JS, and other config file types
- **KNX Official Docs** — Direct link to the [HA KNX Integration](https://www.home-assistant.io/integrations/knx) documentation
- **Woow AI Assistant** — Link to [Woow AI](https://aiot.woowtech.io/blog) for generating KNX YAML configurations based on your devices
- **Step-by-step Guide** — Complete 7-step walkthrough from hardware identification to entity verification
- **HA Restart Button** — One-click restart with safety confirmation checkbox and warning messages
- **Bilingual UI** — Traditional Chinese interface with English documentation

### Installation

1. Copy the `custom_components/woow_knx/` folder into your Home Assistant `config/custom_components/` directory
2. Restart Home Assistant
3. Go to **Settings > Devices & Services > Add Integration**
4. Search for **Woow KNX Setup Guide** and click to install
5. The "KNX Setup Guide" panel will appear in your sidebar

### Usage

#### YAML Editor

1. Open the **KNX Setup Guide** panel from the sidebar
2. Scroll down to the **YAML Editor** section
3. The WebSocket status indicator shows connection state (green = connected)
4. Select a file from the dropdown — its content loads in the editor
5. Edit the content and click **Save** (or press `Ctrl+S`)
6. Use **+ New File** to create new configuration files
7. Use **Refresh** to reload the file list after external changes

#### KNX Configuration Workflow

1. **Check your hardware** — Note your KNX/IP Gateway IP, port, and Group Addresses
2. **Read the official docs** — Visit the [HA KNX documentation](https://www.home-assistant.io/integrations/knx)
3. **Ask the AI assistant** — Use [Woow AI](https://aiot.woowtech.io/blog) to generate YAML config for your devices
4. **Add KNX integration via UI** — Go to Settings > Devices & Services > Add Integration > KNX
5. **Edit YAML** — Use the built-in editor to write your KNX device definitions in `configuration.yaml`
6. **Restart HA** — Use the restart button at the bottom of the panel
7. **Verify** — Check Settings > Devices & Services > KNX for your new entities

### Security

- **Admin-only editing** — WebSocket commands require admin authentication (`@require_admin`)
- **Path traversal protection** — Double-layer defense: `../` stripping + `os.path.realpath()` validation
- **Atomic writes** — Files are written to a temp file first, then atomically renamed via `os.replace()`
- **Permission preservation** — Original file permissions (mode, owner, group) are preserved on overwrite
- **Hidden directory exclusion** — `.storage`, `.git`, `__pycache__`, etc. are excluded from file listings
- **Extension allowlist** — Only approved file types (yaml, json, py, js, conf, etc.) are listed

### File Structure

```
custom_components/woow_knx/
├── __init__.py          # Integration setup, WebSocket handler, file operations
├── config_flow.py       # Config flow for UI-based setup (with duplicate prevention)
├── const.py             # Shared constants (domain, panel title/icon, URLs)
├── manifest.json        # Integration manifest (v2.0.0)
├── strings.json         # Integration strings
├── frontend/
│   └── panel.html       # Complete panel UI with built-in YAML editor (~1100 lines)
└── translations/
    ├── en.json           # English translations
    └── zh-Hant.json      # Traditional Chinese translations
```

### Technical Details

| Item | Detail |
|------|--------|
| HA Version | 2024.1+ |
| Python Dependencies | None (uses HA built-in modules only) |
| Panel Type | iframe (built-in panel) |
| WebSocket Command | `woow_knx/ws` |
| Actions | `list`, `load`, `save` |
| File Write Method | Atomic (temp file + `os.replace()`) |
| Auth Requirement | Admin user (WebSocket), any user (panel view) |

### WebSocket API

The integration registers a `woow_knx/ws` WebSocket command with three actions:

```json
// List files
{"type": "woow_knx/ws", "action": "list", "ext": "yaml", "depth": 10}
// Response: {"files": ["configuration.yaml", "automations.yaml", ...]}

// Load file
{"type": "woow_knx/ws", "action": "load", "path": "configuration.yaml"}
// Response: {"content": "...", "path": "configuration.yaml"}

// Save file
{"type": "woow_knx/ws", "action": "save", "path": "configuration.yaml", "content": "..."}
// Response: {"success": true, "path": "configuration.yaml"}
```

### Requirements

- Home Assistant 2024.1 or later
- No additional HACS repositories, add-ons, or Python packages required

### License

MIT

---

## 繁體中文

一個 Home Assistant 自訂整合套件，在側邊欄提供 KNX 設定引導面板，並內建 **YAML 檔案編輯器** — 無需額外安裝任何附加元件。

### 功能特色

- **側邊欄面板** — 專屬的 KNX 設定引導，直接從 HA 側邊欄存取
- **內建 YAML 編輯器** — 在瀏覽器中直接瀏覽、編輯、儲存任何設定檔
  - 檔案下拉選單自動載入檔案清單
  - 即時 WebSocket 連線至 Home Assistant
  - 原子化檔案寫入（暫存檔 + 重新命名），防止檔案損壞
  - 字體大小控制（A+ / A-），設定自動保存至 localStorage
  - 快捷鍵支援：`Ctrl+S` 儲存、`Tab` 插入 2 個空格
  - 未儲存變更保護（瀏覽器關閉前警告）
  - 支援 YAML、JSON、Python、JS 等設定檔類型
- **KNX 官方文檔** — 直接連結至 [HA KNX 整合](https://www.home-assistant.io/integrations/knx)官方文檔
- **Woow AI 助手** — 連結至 [Woow AI](https://aiot.woowtech.io/blog)，根據您的設備自動產生 KNX YAML 設定
- **步驟式教學** — 完整 7 步驟引導，從硬體確認到實體驗證
- **HA 重啟按鈕** — 一鍵重啟，附安全確認核取方塊與警告訊息
- **繁體中文介面** — 完整的繁體中文操作介面

### 安裝方式

1. 將 `custom_components/woow_knx/` 資料夾複製到您的 Home Assistant `config/custom_components/` 目錄
2. 重新啟動 Home Assistant
3. 前往 **設定 > 裝置與服務 > 新增整合**
4. 搜尋 **Woow KNX Setup Guide** 並點擊安裝
5. 「KNX Setup Guide」面板會出現在您的側邊欄

### 使用說明

#### YAML 編輯器

1. 從側邊欄打開 **KNX Setup Guide** 面板
2. 向下捲動到 **YAML 設定檔編輯器** 區段
3. WebSocket 狀態指示燈顯示連線狀態（綠色圓點 = 已連線）
4. 從下拉選單選擇檔案 — 內容會自動載入編輯器
5. 編輯內容後點擊 **儲存**（或按 `Ctrl+S`）
6. 使用 **+ 新增檔案** 建立新的設定檔
7. 使用 **重新整理** 在外部變更後重新載入檔案清單

#### KNX 設定流程

1. **確認硬體資訊** — 記下您的 KNX/IP Gateway IP 位址、埠號及 Group Address
2. **閱讀官方文檔** — 前往 [HA KNX 文檔](https://www.home-assistant.io/integrations/knx) 了解設定結構
3. **詢問 AI 助手** — 使用 [Woow AI](https://aiot.woowtech.io/blog) 為您的設備產生 YAML 設定
4. **透過 UI 新增 KNX 整合** — 前往 設定 > 裝置與服務 > 新增整合 > KNX
5. **編輯 YAML** — 使用內建編輯器在 `configuration.yaml` 中寫入 KNX 裝置定義
6. **重啟 HA** — 使用面板底部的重啟按鈕
7. **驗證結果** — 前往 設定 > 裝置與服務 > KNX 確認新的實體

### 安全機制

- **僅限管理員編輯** — WebSocket 指令需要管理員驗證（`@require_admin`）
- **路徑穿越防護** — 雙層防禦：`../` 過濾 + `os.path.realpath()` 驗證
- **原子化寫入** — 先寫入暫存檔，再透過 `os.replace()` 原子化重新命名
- **權限保留** — 覆寫時保留原始檔案權限（模式、擁有者、群組）
- **隱藏目錄排除** — `.storage`、`.git`、`__pycache__` 等目錄不會出現在檔案清單中
- **副檔名白名單** — 僅列出核准的檔案類型（yaml、json、py、js、conf 等）

### 檔案結構

```
custom_components/woow_knx/
├── __init__.py          # 整合設定、WebSocket 處理器、檔案操作
├── config_flow.py       # UI 設定流程（含重複安裝防護）
├── const.py             # 共用常數（網域、面板標題/圖示、連結）
├── manifest.json        # 整合資訊清單（v2.0.0）
├── strings.json         # 整合字串
├── frontend/
│   └── panel.html       # 完整面板 UI 含內建 YAML 編輯器（約 1100 行）
└── translations/
    ├── en.json           # 英文翻譯
    └── zh-Hant.json      # 繁體中文翻譯
```

### 技術細節

| 項目 | 說明 |
|------|------|
| HA 版本需求 | 2024.1 以上 |
| Python 依賴 | 無（僅使用 HA 內建模組） |
| 面板類型 | iframe（內建面板） |
| WebSocket 指令 | `woow_knx/ws` |
| 支援操作 | `list`（列表）、`load`（載入）、`save`（儲存） |
| 檔案寫入方式 | 原子化（暫存檔 + `os.replace()`） |
| 驗證需求 | 管理員（WebSocket 操作）、一般使用者（面板瀏覽） |

### WebSocket API

整合註冊了 `woow_knx/ws` WebSocket 指令，提供三個操作：

```json
// 列出檔案
{"type": "woow_knx/ws", "action": "list", "ext": "yaml", "depth": 10}
// 回應：{"files": ["configuration.yaml", "automations.yaml", ...]}

// 載入檔案
{"type": "woow_knx/ws", "action": "load", "path": "configuration.yaml"}
// 回應：{"content": "...", "path": "configuration.yaml"}

// 儲存檔案
{"type": "woow_knx/ws", "action": "save", "path": "configuration.yaml", "content": "..."}
// 回應：{"success": true, "path": "configuration.yaml"}
```

### 系統需求

- Home Assistant 2024.1 或更新版本
- 不需要額外的 HACS 儲存庫、附加元件或 Python 套件

### 授權條款

MIT
