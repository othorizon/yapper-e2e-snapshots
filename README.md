# Yapper E2E Verification Snapshots

Automated visual snapshots captured by the E2E verification workflow in [`othorizon/yapper`](https://github.com/othorizon/yapper).

## Run Info

| Field | Value |
| :--- | :--- |
| **Source Commit** | [`1ed16a7`](https://github.com/othorizon/yapper/commit/1ed16a7d763adb500166e33b80c2971c02142184) (`1ed16a7d763adb500166e33b80c2971c02142184`) |
| **Ref / PR** | `main` |
| **Workflow Run** | [#73 (`49275772672`)](https://github.com/othorizon/yapper/actions/runs/49275772672/attempts/1) |
| **Event / Actor** | `push` by `othorizon` |
| **Captured At (UTC)** | `2026-12-14 11:39:25 UTC` |
| **Total Screenshots** | 17 |

## Platform Overview

| Platform | Job Result | Manifest | Screenshots |
| :--- | :--- | :--- | ---: |
| [Admin & Cloud API (Ubuntu)](#admin--cloud-api-ubuntu) | ✅ Passed | `present` | 9 |
| [Desktop (Windows)](#desktop-windows) | ❌ Failed | `missing` | 3 |
| [Desktop (macOS)](#desktop-macos) | ✅ Passed | `present` | 5 |

## Admin & Cloud API (Ubuntu)

**Status:** ✅ Passed · **Screenshots:** 9

<table>
  <tr>
    <td valign="top" width="50%"><a href="./admin/01-admin-login.png"><img src="./admin/01-admin-login.png" alt="Admin Portal login screen with OIDC SSO &amp; Dev Login" width="460" /></a><br /><strong>Admin Portal login screen with OIDC SSO &amp; Dev Login</strong><br /><sub><code>01-admin-login.png</code> · 1440×900 · 34 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/02-admin-overview-oidc.png"><img src="./admin/02-admin-overview-oidc.png" alt="Signed in via Mock OIDC — Overview &amp; Quota dashboard" width="460" /></a><br /><strong>Signed in via Mock OIDC — Overview &amp; Quota dashboard</strong><br /><sub><code>02-admin-overview-oidc.png</code> · 1440×900 · 75 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/03-admin-projects-items.png"><img src="./admin/03-admin-projects-items.png" alt="Created Team Cloud project and project-shared item" width="460" /></a><br /><strong>Created Team Cloud project and project-shared item</strong><br /><sub><code>03-admin-projects-items.png</code> · 1440×900 · 90 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/04-admin-share-acl.png"><img src="./admin/04-admin-share-acl.png" alt="Project settings modal — invite-only visibility, daily report switch, and read-only teammate ACL" width="460" /></a><br /><strong>Project settings modal — invite-only visibility, daily report switch, and read-only teammate ACL</strong><br /><sub><code>04-admin-share-acl.png</code> · 1440×900 · 111 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/05-admin-mcp-token.png"><img src="./admin/05-admin-mcp-token.png" alt="Streamable HTTP MCP personal token generated" width="460" /></a><br /><strong>Streamable HTTP MCP personal token generated</strong><br /><sub><code>05-admin-mcp-token.png</code> · 1440×900 · 86 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/06-admin-members.png"><img src="./admin/06-admin-members.png" alt="Admin view — Team members and quota controls" width="460" /></a><br /><strong>Admin view — Team members and quota controls</strong><br /><sub><code>06-admin-members.png</code> · 1440×900 · 68 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/07-admin-models.png"><img src="./admin/07-admin-models.png" alt="Admin view — Bailian model catalog and proxy settings" width="460" /></a><br /><strong>Admin view — Bailian model catalog and proxy settings</strong><br /><sub><code>07-admin-models.png</code> · 1440×900 · 71 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/08-admin-all-projects.png"><img src="./admin/08-admin-all-projects.png" alt="Admin console — All projects (including private) with reports, overview, and notes" width="460" /></a><br /><strong>Admin console — All projects (including private) with reports, overview, and notes</strong><br /><sub><code>08-admin-all-projects.png</code> · 1440×900 · 87 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/09-admin-usage-assets.png"><img src="./admin/09-admin-usage-assets.png" alt="Admin view — Usage ledger and archived voice assets" width="460" /></a><br /><strong>Admin view — Usage ledger and archived voice assets</strong><br /><sub><code>09-admin-usage-assets.png</code> · 1440×900 · 94 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Desktop (Windows)

**Status:** ❌ Failed · **Screenshots:** 3 · *(partial capture: `manifest.json` was not written before the job ended)*

<table>
  <tr>
    <td valign="top" width="50%"><a href="./windows/01-windows-login-gate.png"><img src="./windows/01-windows-login-gate.png" alt="01 windows login gate" width="460" /></a><br /><strong>01 windows login gate</strong><br /><sub><code>01-windows-login-gate.png</code> · 420×580 · 32 KB · unlisted</sub></td>
    <td valign="top" width="50%"><a href="./windows/02-windows-workspace.png"><img src="./windows/02-windows-workspace.png" alt="02 windows workspace" width="460" /></a><br /><strong>02 windows workspace</strong><br /><sub><code>02-windows-workspace.png</code> · 880×600 · 86 KB · unlisted</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./windows/99-failure-state.png"><img src="./windows/99-failure-state.png" alt="99 failure state" width="460" /></a><br /><strong>99 failure state</strong><br /><sub><code>99-failure-state.png</code> · 880×600 · 86 KB · unlisted</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Desktop (macOS)

**Status:** ✅ Passed · **Screenshots:** 5

<table>
  <tr>
    <td valign="top" width="50%"><a href="./macos/01-macos-login-gate.png"><img src="./macos/01-macos-login-gate.png" alt="macOS Yapper.app signed-out Team Cloud Login Gate" width="460" /></a><br /><strong>macOS Yapper.app signed-out Team Cloud Login Gate</strong><br /><sub><code>01-macos-login-gate.png</code> · 392×261 · 28 KB</sub></td>
    <td valign="top" width="50%"><a href="./macos/02-macos-main-workspace.png"><img src="./macos/02-macos-main-workspace.png" alt="macOS Yapper.app signed-in Team Cloud workspace" width="460" /></a><br /><strong>macOS Yapper.app signed-in Team Cloud workspace</strong><br /><sub><code>02-macos-main-workspace.png</code> · 1320×684 · 87 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./macos/02b-macos-item-detail.png"><img src="./macos/02b-macos-item-detail.png" alt="macOS Yapper.app synced item detail showing per-frame screenshot note and voice player" width="460" /></a><br /><strong>macOS Yapper.app synced item detail showing per-frame screenshot note and voice player</strong><br /><sub><code>02b-macos-item-detail.png</code> · 1320×684 · 56 KB</sub></td>
    <td valign="top" width="50%"><a href="./macos/03-macos-settings-account.png"><img src="./macos/03-macos-settings-account.png" alt="macOS Yapper.app Settings -&gt; Account pane" width="460" /></a><br /><strong>macOS Yapper.app Settings -&gt; Account pane</strong><br /><sub><code>03-macos-settings-account.png</code> · 860×620 · 73 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./macos/04-macos-after-snap.png"><img src="./macos/04-macos-after-snap.png" alt="macOS Yapper.app main window after fixture Snap capture" width="460" /></a><br /><strong>macOS Yapper.app main window after fixture Snap capture</strong><br /><sub><code>04-macos-after-snap.png</code> · 1320×684 · 56 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>
