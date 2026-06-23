# Product Addition Engineering Handoff

Use this after PM creates a `Product Addition` issue. PM should not fill app enum names, native enum names, engineering review, or Codex prompts. Engineering owns those decisions.

## PM Issue Contract

- PM fills product display name, launch intent, request type, reference product, SN/modeler, setup identifiers, setup scope, capability answers, UI display scope, and QA context.
- PM does not fill `SPOTCAM_*` internal app product keys.
- PM does not fill `JJR_SPOTCAM_*` native enum names.
- PM does not fill Engineering Review.
- PM does not fill Codex prompt.
- There is no standalone `Product code / hardware name` field. PM-known serial number, modeler, hardware name, firmware model name, firmware/API alias, setup identifier, and casing notes belong in `SN / Modeler`.
- AP mode SSID pattern and BLE advertising name / prefix are setup identifiers. PM should fill them in `SN / Modeler` when known; QA may also record actual scanned values in `Acceptance and QA`.
- The add-camera flow option `BLE Wi-Fi / camera scans Wi-Fi via BLE` means the camera scans Wi-Fi networks through BLE GATT and returns the list to the app. Do not split this into separate PM choices unless engineering later adds a real separate implementation path.

## Ownership

| Item | Owner | Notes |
| --- | --- | --- |
| Product display name, SN/modeler, launch intent, capability answers | PM | PM may use `Unknown` when firmware or engineering confirmation is needed. |
| Hardware name, firmware model name, firmware/API aliases | PM | Put these in `SN / Modeler` notes when known. Engineering confirms whether they affect code mapping. |
| AP mode SSID pattern, BLE advertising name / prefix | PM / QA | Put expected values in `SN / Modeler`; put actual scanned test values in `Acceptance and QA` when available. Engineering confirms scan filter or setup routing impact. |
| Internal app product key, such as `SPOTCAM_*` | Engineering | Codex may propose a candidate, but engineering must confirm it. |
| Native enum name, such as `JJR_SPOTCAM_*` | Engineering | Codex may propose a candidate. Only append/order-safe native enum changes should be approved. |
| Final tier, risk, blockers, execution order | Engineering | Add this as an issue comment before Codex implementation. |
| Codex prompt | Engineering | Paste into Codex only after PM fields and engineering review are complete. |

## Engineering Review Comment Template

Paste this as a comment on the PM issue after review.

```markdown
## Engineering Review

Final tier: SN-only / Add-camera / Full-launch / Display-asset-only

Reference implementation:
- Product:
- SN/modeler:
- Behavior to reuse:

SN/modeler review:
- New prefixes:
- Existing equivalent prefixes:
- Firmware/API alias or casing notes:
- AP mode SSID pattern:
- BLE advertising name / prefix:
- Hardware / firmware model name notes:
- Mapping impact:
- Add-camera scan filter / setup routing impact:

Internal app product key:
- Proposed:
- Confirmed by:

Native model:
- Required: Yes / No
- Proposed native enum:
- Confirmed by:

Risk level: Low / Medium / High

Phone / pad scope:
- Phone:
- Pad:

Add-camera / change Wi-Fi scope:
- Manual add-camera list:
- Add-camera category:
- Add-camera flow:
- Change Wi-Fi:
- Setup identifiers:

Capability decisions:
- Live RTMP / P2P:
- Two-way audio:
- Full duplex audio:
- Four-channel live:
- Event:
- MQTT:
- SD card:
- Activity Zone:
- Motion Mask:
- VCA object:
- VCA face cover:
- Siren:
- Spotlight:
- PTZ:
- Doorbell flow:
- Cloud export:
- Free trial / plan UI:
- Firmware upgrade special case:
- Native model support required:

UI / asset decisions:
- Product display name:
- Product card image:
- LED/reset/help images:
- New strings:
- UI display scope:

Blockers / missing PM info:
- TBD

Manual QA owner:
-

Codex execution order:
1. Read product addition workflows and PM issue.
2. Run pre-audit.
3. Confirm final touched areas and blockers.
4. Implement smallest safe change.
5. Run tier-aligned validation.
6. Produce change report.
```

## Codex Prompt Template

Paste this into Codex after the engineering review comment is complete.

```text
請在 E:\Github\SpotCam 專案中處理這份 Product Addition GitHub Issue。

Issue:
<貼上 PM issue 內容>

Engineering review:
<貼上 Engineering Review comment>

請先閱讀：
- AGENTS.md
- docs/agent-workflows/product-addition-intake.md
- docs/agent-workflows/product-addition-tiers.md
- docs/agent-workflows/product-addition-audit.md
- docs/agent-workflows/product-addition-validation.md
- docs/agent-workflows/change-report.md

執行要求：
1. 先判斷 final tier 是否合理。
2. 先根據 PM issue 與 Engineering review 產出 pre-audit。
3. 確認 SN/modeler、hardware name、firmware model name、firmware/API alias 是否只需備註，或需要實際 code mapping。
4. `SPOTCAM_*` internal product key 與 `JJR_SPOTCAM_*` native enum 只能提出候選，不可自行視為已定案。
5. 如果 Native model required 是 Yes，請特別檢查 native model mapping guard。
6. 如果 add-camera flow 是 `BLE Wi-Fi / camera scans Wi-Fi via BLE`，請對照現有 BLE_WIFI 實作，不要拆成兩個不同流程。
7. 確認 AP mode SSID pattern 與 BLE advertising name / prefix 是否影響 add-camera scan filter、BLE scan 或 setup routing；若 PM/QA 未提供且實作需要，列為 blocker。
8. 找出 blockers / missing PM info，若有阻擋實作的資訊缺口，先停止並回報。

請依照 tier 執行最小必要修改，完成後執行靜態檢查與對應驗證，並產出 docs/reports/<task-slug>/report.md。若需要 emulator 或實機驗證，請在 report 中列出人工測試步驟與尚未執行的風險。
```

## Notes For Engineering

- Do not ask PM to provide `SPOTCAM_*` or `JJR_SPOTCAM_*`; those are codebase decisions.
- If Codex proposes an enum/key, treat it as a candidate until engineering approves it.
- If PM provides a hardware name or firmware model name, confirm whether it appears in server or firmware responses before mapping it in code.
- If PM or QA provides AP SSID or BLE advertising values, confirm whether they are only QA notes or whether app code uses them for scan filters, matching, or setup routing.
- If PM answers `Unknown` for native, PTZ, audio, VCA, or firmware behavior, either block implementation or use the higher-risk tier and document the uncertainty.
- For Full-launch products, static checks and builds do not replace live/audio/PTZ/native real-device QA.
