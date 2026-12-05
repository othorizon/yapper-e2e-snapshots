# Yapper E2E Verification Snapshots

Automated visual snapshots captured by the E2E verification workflow in [`othorizon/yapper`](https://github.com/othorizon/yapper).

## Run Info

| Field | Value |
| :--- | :--- |
| **Source Commit** | [`75f9126`](https://github.com/othorizon/yapper/commit/75f9126e7ebd1c3e727b99668f9371af95c3574a) (`75f9126e7ebd1c3e727b99668f9371af95c3574a`) |
| **Ref / PR** | [PR #19](https://github.com/othorizon/yapper/pull/19) (`feat/project-centric`) |
| **Workflow Run** | [#25 (`47521926659`)](https://github.com/othorizon/yapper/actions/runs/47521926659/attempts/1) |
| **Event / Actor** | `pull_request` by `othorizon` |
| **Captured At (UTC)** | `2026-12-05 13:00:55 UTC` |
| **Total Screenshots** | 14 |

## Platform Overview

| Platform | Job Result | Manifest | Screenshots |
| :--- | :--- | :--- | ---: |
| [Admin & Cloud API (Ubuntu)](#admin--cloud-api-ubuntu) | ❌ Failed | `missing` | 3 |
| [Desktop (Windows)](#desktop-windows) | ✅ Passed | `present` | 6 |
| [Desktop (macOS)](#desktop-macos) | ✅ Passed | `present` | 5 |

## Admin & Cloud API (Ubuntu)

**Status:** ❌ Failed · **Screenshots:** 3 · *(partial capture: `manifest.json` was not written before the job ended)*

<table>
  <tr>
    <td valign="top" width="50%"><a href="./admin/01-admin-login.png"><img src="./admin/01-admin-login.png" alt="01 admin login" width="460" /></a><br /><strong>01 admin login</strong><br /><sub><code>01-admin-login.png</code> · 1440×900 · 44 KB · unlisted</sub></td>
    <td valign="top" width="50%"><a href="./admin/02-admin-overview-oidc.png"><img src="./admin/02-admin-overview-oidc.png" alt="02 admin overview oidc" width="460" /></a><br /><strong>02 admin overview oidc</strong><br /><sub><code>02-admin-overview-oidc.png</code> · 1440×900 · 72 KB · unlisted</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/03-admin-projects-items.png"><img src="./admin/03-admin-projects-items.png" alt="03 admin projects items" width="460" /></a><br /><strong>03 admin projects items</strong><br /><sub><code>03-admin-projects-items.png</code> · 1440×900 · 78 KB · unlisted</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Desktop (Windows)

**Status:** ✅ Passed · **Screenshots:** 6

<table>
  <tr>
    <td valign="top" width="50%"><a href="./windows/01-windows-login-gate.png"><img src="./windows/01-windows-login-gate.png" alt="Windows Yapper signed-out Team Cloud Login Gate" width="460" /></a><br /><strong>Windows Yapper signed-out Team Cloud Login Gate</strong><br /><sub><code>01-windows-login-gate.png</code> · 420×562 · 31 KB</sub></td>
    <td valign="top" width="50%"><a href="./windows/02-windows-workspace.png"><img src="./windows/02-windows-workspace.png" alt="Windows Yapper signed-in Team Cloud workspace" width="460" /></a><br /><strong>Windows Yapper signed-in Team Cloud workspace</strong><br /><sub><code>02-windows-workspace.png</code> · 1008×681 · 54 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./windows/03-windows-new-project-modal.png"><img src="./windows/03-windows-new-project-modal.png" alt="Centered New Cloud Project modal sheet" width="460" /></a><br /><strong>Centered New Cloud Project modal sheet</strong><br /><sub><code>03-windows-new-project-modal.png</code> · 1008×681 · 57 KB</sub></td>
    <td valign="top" width="50%"><a href="./windows/04-windows-project-created.png"><img src="./windows/04-windows-project-created.png" alt="Cloud project created and listed in sidebar" width="460" /></a><br /><strong>Cloud project created and listed in sidebar</strong><br /><sub><code>04-windows-project-created.png</code> · 1008×681 · 47 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./windows/05-windows-item-detail.png"><img src="./windows/05-windows-item-detail.png" alt="Synced Team Cloud item opened in Review pane with per-frame screenshot note and voice player" width="460" /></a><br /><strong>Synced Team Cloud item opened in Review pane with per-frame screenshot note and voice player</strong><br /><sub><code>05-windows-item-detail.png</code> · 1008×681 · 50 KB</sub></td>
    <td valign="top" width="50%"><a href="./windows/06-windows-settings-account-mcp.png"><img src="./windows/06-windows-settings-account-mcp.png" alt="Settings -&gt; Account showing quota and newly minted MCP token" width="460" /></a><br /><strong>Settings -&gt; Account showing quota and newly minted MCP token</strong><br /><sub><code>06-windows-settings-account-mcp.png</code> · 1008×681 · 59 KB</sub></td>
  </tr>
</table>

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
    <td valign="top" width="50%"><a href="./macos/04-macos-after-snap.png"><img src="./macos/04-macos-after-snap.png" alt="macOS Yapper.app main window after fixture Snap capture" width="460" /></a><br /><strong>macOS Yapper.app main window after fixture Snap capture</strong><br /><sub><code>04-macos-after-snap.png</code> · 1320×684 · 56 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>
