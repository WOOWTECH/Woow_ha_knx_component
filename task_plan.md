# Task Plan: Woow KNX Integration Full Test

## Goal
Deploy `woow_knx` integration in a Podman HA container (port 18123), verify panel registration, sidebar display, all UI elements, restart button functionality, and KNX YAML config loading with fake devices.

## Current Phase
COMPLETE — All phases finished

## Phases

### Phase 1: Podman HA Container Setup
- [x] Pull and run HA container on port 18123
- [x] Verify HA starts and is accessible
- [x] Complete onboarding (admin/admin123)
- **Status:** complete

### Phase 2: Deploy Integration
- [x] Copy `custom_components/woow_knx/` into container
- [x] Restart HA to pick up custom component
- [x] Add integration via UI (Settings → Devices & Services → Add Integration)
- [x] Verify sidebar panel appears
- **Status:** complete

### Phase 3: Panel UI Testing
- [x] Verify panel loads in sidebar iframe
- [x] Check all sections render (7 steps + Tools + Restart)
- [x] Verify all external links are correct URLs
- [x] Test dark mode / responsive layout
- [x] Test restart checkbox enables/disables button
- **Status:** complete

### Phase 4: KNX Fake Device YAML Test
- [x] Write KNX YAML config with fake devices into configuration.yaml
- [x] Restart HA via panel restart button
- [x] Verify HA restarts successfully
- [x] Check KNX entities (require real gateway — expected)
- **Status:** complete

### Phase 5: Uninstall & Edge Case Testing
- [x] Remove integration via API
- [x] Verify sidebar panel is removed
- [x] Re-add integration, verify panel returns
- [x] Test duplicate install prevention (abort: already_configured)
- **Status:** complete

### Phase 6: Results & Cleanup
- [x] Document all test results in progress.md
- [x] Commit test results and code fixes
- **Status:** complete

## Key Questions — Answered
1. Does HA recognize the custom component after copy? → **YES** (after API fix)
2. Does iframe panel load correctly inside HA sidebar? → **YES**
3. Does restart button actually call homeassistant.restart? → **YES**
4. Do KNX entities appear from YAML-only config? → **NO** (requires real gateway connection via UI, expected behavior)

## Decisions Made
| Decision | Rationale |
|----------|-----------|
| Use Podman (not Docker) | User specified Podman |
| Port 18123 | User specified |
| admin/admin123 | User specified credentials |
| Plan B: YAML-only fake devices | No real KNX hardware needed, tests config loading |
| HA container image: ghcr.io/home-assistant/home-assistant | Official image, works with Podman |

## Errors Encountered
| Error | Attempt | Resolution |
|-------|---------|------------|
| `register_static_path` AttributeError | 1 | Use `async_register_static_paths` with `StaticPathConfig` |
| KNX `tunneling:` invalid in YAML | 1 | Connection config via UI only; removed from YAML |
| KNX `cannot_connect` with fake IP | - | Expected: no real gateway |

## Notes
- Container name: `homeassistant`
- HA URL: `http://localhost:18123`
- **Final result: 16/16 tests PASSED**
