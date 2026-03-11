# Findings & Decisions

## Requirements
- Deploy woow_knx integration in Podman HA container
- Port 18123, credentials admin/admin123
- Test sidebar panel registration, UI rendering, restart button
- Use fake KNX devices (YAML-only, no real hardware)
- Verify entities appear after restart

## Research Findings
- HA official container: `ghcr.io/home-assistant/home-assistant:stable`
- Custom components go in `/config/custom_components/`
- HA onboarding creates first user account
- KNX integration is built-in to HA, YAML config triggers entity creation
- iframe panels require `register_static_path` + `async_register_built_in_panel`

## Technical Decisions
| Decision | Rationale |
|----------|-----------|
| Podman run with --network=host alternative: -p 18123:8123 | Port mapping is cleaner for testing |
| Mount local config dir to /config | Easy to inject custom_components |
| Use HA REST API for onboarding | Faster than browser-based onboarding |

## Issues Encountered
| Issue | Resolution |
|-------|------------|
|       |            |

## Resources
- HA Container docs: https://www.home-assistant.io/installation/linux#docker
- KNX integration: https://www.home-assistant.io/integrations/knx
- Podman docs: https://docs.podman.io/

## Visual/Browser Findings
-

---
*Update this file after every 2 view/browser/search operations*
