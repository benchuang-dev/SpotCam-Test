# Product Addition Engineering Handoff

Use this after PM creates a `Product Addition` issue. PM should not fill app enum names, native enum names, engineering review, or Codex prompts. Engineering owns those decisions.

## Ownership

| Item | Owner | Notes |
| --- | --- | --- |
| Product display name, SN/modeler, launch intent, capability answers | PM | PM may use `Unknown` when firmware or engineering confirmation is needed. |
| Internal app product key, such as `SPOTCAM_*` | Engineering | Codex may propose a candidate, but engineering must confirm it. |
| Native enum name, such as `JJR_SPOTCAM_*` | Engineering | Codex may propose a candidate. Only append/order-safe native enum changes should be approved. |
| Final tier, risk, blockers, execution order | Engineering | Add this as an issue comment before Codex implementation. |
| Codex prompt | Engineering | Paste into Codex only after PM fields and engineering review are complete. |

## Engineering Review Comment Template

Paste this as a comment on the PM issue after review.

```markdown
## Engineering Review

Final tier: SN-only / Add-camera / Full-launch

Reference implementation:
- Product:
- SN/modeler:
- Behavior to reuse:

Internal app product key:
- Proposed:
- Confirmed by:

Native model:
- Required: Yes / No
- Proposed native enum:
- Confirmed by:

Risk level: Low / Medium / High

Phone / pad scope:
- Phone: Yes / No
- Pad: Yes / No

Add-camera / change Wi-Fi scope:
- Manual add-camera list:
- Add-camera flow:
- Change Wi-Fi:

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
請在 E:\Github\SpotCam 依照此 GitHub Issue 新增產品支援。

Issue:
<貼 PM issue 本文>

Engineering review:
<貼 Engineering Review comment>

請先讀取：
- AGENTS.md
- docs/agent-workflows/product-addition-intake.md
- docs/agent-workflows/product-addition-tiers.md
- docs/agent-workflows/product-addition-audit.md
- docs/agent-workflows/product-addition-validation.md
- docs/agent-workflows/change-report.md

請先做非修改性盤點：
1. 確認 final tier 與升級理由。
2. 列出本次預計碰到的檔案群。
3. 跑 product addition audit。
4. 若 Native model required 是 Yes，跑 native model mapping guard。
5. 列出 blockers / missing PM info。

確認範圍後再實作。實作後請依 tier 執行驗證，產出 docs/reports/<task-slug>/report.md，並明確記錄未執行的實機或 emulator 驗證。
```

## Notes For Engineering

- Do not ask PM to provide `SPOTCAM_*` or `JJR_SPOTCAM_*`; those are codebase decisions.
- If Codex proposes an enum/key, treat it as a candidate until engineering approves it.
- If PM answers `Unknown` for native, PTZ, audio, VCA, or firmware behavior, either block implementation or use the higher-risk tier and document the uncertainty.
- For Full-launch products, static checks and builds do not replace live/audio/PTZ/native real-device QA.
