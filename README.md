# Yapper E2E Verification Snapshots

Automated visual snapshots captured by the E2E verification workflow in [`othorizon/yapper`](https://github.com/othorizon/yapper).

## Run Info

| Field | Value |
| :--- | :--- |
| **Source Commit** | [`d9f02f7`](https://github.com/othorizon/yapper/commit/d9f02f760feb56e61931f3287d90d597d27fbbe0) (`d9f02f760feb56e61931f3287d90d597d27fbbe0`) |
| **Ref / PR** | [PR #19](https://github.com/othorizon/yapper/pull/19) (`feat/project-centric`) |
| **Workflow Run** | [#33 (`47594119095`)](https://github.com/othorizon/yapper/actions/runs/47594119095/attempts/1) |
| **Event / Actor** | `pull_request` by `othorizon` |
| **Captured At (UTC)** | `2026-12-06 01:49:56 UTC` |
| **Total Screenshots** | 8 |

## Platform Overview

| Platform | Job Result | Manifest | Screenshots |
| :--- | :--- | :--- | ---: |
| [Admin & Cloud API (Ubuntu)](#admin--cloud-api-ubuntu) | ❌ Failed | `missing` | 3 |
| [Desktop (Windows)](#desktop-windows) | ❌ Failed | `missing` | 0 |
| [Desktop (macOS)](#desktop-macos) | ✅ Passed | `present` | 5 |

## Admin & Cloud API (Ubuntu)

**Status:** ❌ Failed · **Screenshots:** 3 · *(partial capture: `manifest.json` was not written before the job ended)*

<table>
  <tr>
    <td valign="top" width="50%"><a href="./admin/01-admin-login.png"><img src="./admin/01-admin-login.png" alt="01 admin login" width="460" /></a><br /><strong>01 admin login</strong><br /><sub><code>01-admin-login.png</code> · 1440×900 · 44 KB · unlisted</sub></td>
    <td valign="top" width="50%"><a href="./admin/02-admin-overview-oidc.png"><img src="./admin/02-admin-overview-oidc.png" alt="02 admin overview oidc" width="460" /></a><br /><strong>02 admin overview oidc</strong><br /><sub><code>02-admin-overview-oidc.png</code> · 1440×900 · 72 KB · unlisted</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/03-admin-projects-items.png"><img src="./admin/03-admin-projects-items.png" alt="03 admin projects items" width="460" /></a><br /><strong>03 admin projects items</strong><br /><sub><code>03-admin-projects-items.png</code> · 1440×900 · 82 KB · unlisted</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Desktop (Windows)

**Status:** ❌ Failed · **Screenshots:** 0

_No screenshots captured for this platform in this run. Inspect the workflow artifact logs for details._

## Desktop (macOS)

**Status:** ✅ Passed · **Screenshots:** 5

<table>
  <tr>
    <td valign="top" width="50%"><a href="./macos/01-macos-login-gate.png"><img src="./macos/01-macos-login-gate.png" alt="macOS Yapper.app signed-out Team Cloud Login Gate" width="460" /></a><br /><strong>macOS Yapper.app signed-out Team Cloud Login Gate</strong><br /><sub><code>01-macos-login-gate.png</code> · 392×261 · 27 KB</sub></td>
    <td valign="top" width="50%"><a href="./macos/02-macos-main-workspace.png"><img src="./macos/02-macos-main-workspace.png" alt="macOS Yapper.app signed-in Team Cloud workspace" width="460" /></a><br /><strong>macOS Yapper.app signed-in Team Cloud workspace</strong><br /><sub><code>02-macos-main-workspace.png</code> · 1320×684 · 87 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./macos/02b-macos-item-detail.png"><img src="./macos/02b-macos-item-detail.png" alt="macOS Yapper.app synced item detail showing per-frame screenshot note and voice player" width="460" /></a><br /><strong>macOS Yapper.app synced item detail showing per-frame screenshot note and voice player</strong><br /><sub><code>02b-macos-item-detail.png</code> · 1320×684 · 56 KB</sub></td>
    <td valign="top" width="50%"><a href="./macos/03-macos-settings-account.png"><img src="./macos/03-macos-settings-account.png" alt="macOS Yapper.app Settings -&gt; Account pane" width="460" /></a><br /><strong>macOS Yapper.app Settings -&gt; Account pane</strong><br /><sub><code>03-macos-settings-account.png</code> · 860×620 · 71 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./macos/04-macos-after-snap.png"><img src="./macos/04-macos-after-snap.png" alt="macOS Yapper.app main window after fixture Snap capture" width="460" /></a><br /><strong>macOS Yapper.app main window after fixture Snap capture</strong><br /><sub><code>04-macos-after-snap.png</code> · 1320×684 · 57 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>
