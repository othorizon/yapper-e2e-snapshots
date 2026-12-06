# Yapper E2E Verification Snapshots

Automated visual snapshots captured by the E2E verification workflow in [`othorizon/yapper`](https://github.com/othorizon/yapper).

## Run Info

| Field | Value |
| :--- | :--- |
| **Source Commit** | [`499a51d`](https://github.com/othorizon/yapper/commit/499a51d8422d2ede1c915b6c543b6bfcc6a9ce33) (`499a51d8422d2ede1c915b6c543b6bfcc6a9ce33`) |
| **Ref / PR** | [PR #19](https://github.com/othorizon/yapper/pull/19) (`feat/project-centric`) |
| **Workflow Run** | [#37 (`47598600919`)](https://github.com/othorizon/yapper/actions/runs/47598600919/attempts/1) |
| **Event / Actor** | `pull_request` by `othorizon` |
| **Captured At (UTC)** | `2026-12-06 02:40:34 UTC` |
| **Total Screenshots** | 15 |

## Platform Overview

| Platform | Job Result | Manifest | Screenshots |
| :--- | :--- | :--- | ---: |
| [Admin & Cloud API (Ubuntu)](#admin--cloud-api-ubuntu) | ✅ Passed | `present` | 9 |
| [Desktop (Windows)](#desktop-windows) | ❌ Failed | `missing` | 1 |
| [Desktop (macOS)](#desktop-macos) | ✅ Passed | `present` | 5 |

## Admin & Cloud API (Ubuntu)

**Status:** ✅ Passed · **Screenshots:** 9

<table>
  <tr>
    <td valign="top" width="50%"><a href="./admin/01-admin-login.png"><img src="./admin/01-admin-login.png" alt="Admin Portal login screen with OIDC SSO &amp; Dev Login" width="460" /></a><br /><strong>Admin Portal login screen with OIDC SSO &amp; Dev Login</strong><br /><sub><code>01-admin-login.png</code> · 1440×900 · 44 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/02-admin-overview-oidc.png"><img src="./admin/02-admin-overview-oidc.png" alt="Signed in via Mock OIDC — Overview &amp; Quota dashboard" width="460" /></a><br /><strong>Signed in via Mock OIDC — Overview &amp; Quota dashboard</strong><br /><sub><code>02-admin-overview-oidc.png</code> · 1440×900 · 73 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/03-admin-projects-items.png"><img src="./admin/03-admin-projects-items.png" alt="Created Team Cloud project and item" width="460" /></a><br /><strong>Created Team Cloud project and item</strong><br /><sub><code>03-admin-projects-items.png</code> · 1440×900 · 83 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/04-admin-share-acl.png"><img src="./admin/04-admin-share-acl.png" alt="Project settings modal — invite-only visibility, daily report switch, and read-only teammate ACL" width="460" /></a><br /><strong>Project settings modal — invite-only visibility, daily report switch, and read-only teammate ACL</strong><br /><sub><code>04-admin-share-acl.png</code> · 1440×900 · 102 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/05-admin-mcp-token.png"><img src="./admin/05-admin-mcp-token.png" alt="Streamable HTTP MCP personal token generated" width="460" /></a><br /><strong>Streamable HTTP MCP personal token generated</strong><br /><sub><code>05-admin-mcp-token.png</code> · 1440×900 · 84 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/06-admin-members.png"><img src="./admin/06-admin-members.png" alt="Admin view — Team members and quota controls" width="460" /></a><br /><strong>Admin view — Team members and quota controls</strong><br /><sub><code>06-admin-members.png</code> · 1440×900 · 65 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/07-admin-models.png"><img src="./admin/07-admin-models.png" alt="Admin view — Bailian model catalog and proxy settings" width="460" /></a><br /><strong>Admin view — Bailian model catalog and proxy settings</strong><br /><sub><code>07-admin-models.png</code> · 1440×900 · 68 KB</sub></td>
    <td valign="top" width="50%"><a href="./admin/08-admin-all-projects.png"><img src="./admin/08-admin-all-projects.png" alt="Admin console — All projects (including private) with reports, overview, and notes" width="460" /></a><br /><strong>Admin console — All projects (including private) with reports, overview, and notes</strong><br /><sub><code>08-admin-all-projects.png</code> · 1440×900 · 83 KB</sub></td>
  </tr>
  <tr>
    <td valign="top" width="50%"><a href="./admin/09-admin-usage-assets.png"><img src="./admin/09-admin-usage-assets.png" alt="Admin view — Usage ledger and archived voice assets" width="460" /></a><br /><strong>Admin view — Usage ledger and archived voice assets</strong><br /><sub><code>09-admin-usage-assets.png</code> · 1440×900 · 93 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>

## Desktop (Windows)

**Status:** ❌ Failed · **Screenshots:** 1 · *(partial capture: `manifest.json` was not written before the job ended)*

<table>
  <tr>
    <td valign="top" width="50%"><a href="./windows/99-failure-state.png"><img src="./windows/99-failure-state.png" alt="99 failure state" width="460" /></a><br /><strong>99 failure state</strong><br /><sub><code>99-failure-state.png</code> · 420×360 · 12 KB · unlisted</sub></td>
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
    <td valign="top" width="50%"><a href="./macos/04-macos-after-snap.png"><img src="./macos/04-macos-after-snap.png" alt="macOS Yapper.app main window after fixture Snap capture" width="460" /></a><br /><strong>macOS Yapper.app main window after fixture Snap capture</strong><br /><sub><code>04-macos-after-snap.png</code> · 1320×684 · 57 KB</sub></td>
    <td width="50%"></td>
  </tr>
</table>
