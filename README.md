# Woow HA KNX Component

A custom Home Assistant integration that provides a sidebar panel for KNX device configuration guidance.

## Features

- **Sidebar Dashboard** — Adds a dedicated panel in the HA sidebar with KNX setup instructions
- **Official Docs Link** — Direct link to the [HA KNX Integration](https://www.home-assistant.io/integrations/knx) documentation
- **AI Assistant Link** — Link to [Woow AI Assistant](https://aiot.woowtech.io/blog) for generating KNX YAML configurations
- **Step-by-step Guide** — Complete walkthrough from hardware setup to entity verification
- **Config Editor Recommendations** — Links to [config-editor](https://github.com/junkfix/config-editor) and [config-editor-card](https://github.com/junkfix/config-editor-card) for in-browser YAML editing
- **HA Restart Button** — One-click restart with safety confirmation checkbox and warning messages

## Installation

1. Copy `custom_components/woow_knx/` to your Home Assistant `custom_components/` directory
2. Restart Home Assistant
3. Go to **Settings → Devices & Services → Add Integration**
4. Search for **Woow KNX Setup Guide** and install
5. The panel will appear in your sidebar

## File Structure

```
custom_components/woow_knx/
├── __init__.py          # Integration setup, registers sidebar panel
├── config_flow.py       # Config flow for UI-based setup
├── const.py             # Shared constants
├── manifest.json        # Integration manifest
├── strings.json         # Integration strings
├── frontend/
│   └── panel.html       # Sidebar panel dashboard UI
└── translations/
    ├── en.json           # English translations
    └── zh-Hant.json      # Traditional Chinese translations
```

## Requirements

- Home Assistant 2024.1+
- No additional dependencies required
