<h1><img src="assets/screenshots/cori.png" alt="Cori desktop companion" width="120" align="absmiddle"> Cori</h1>

English | [简体中文](README.zh-CN.md)

**Corint Desktop for macOS and Windows.** Meet Cori, your desktop companion for Corint. Start a task, keep an eye on its progress, and get a reminder when a result is ready or Corint needs your input. Open the conversation in Corint Web to read the full result, answer questions, or review a request.

[Download Corint Desktop](https://github.com/corintai/corint-desktop-releases/releases/latest)

## Install

You will need a Corint account and the Web address you use to sign in. If your organization provides Corint, ask your administrator for these details.

Choose the installer for your computer from the [latest release](https://github.com/corintai/corint-desktop-releases/releases/latest):

| Your computer | Download | Installation |
| --- | --- | --- |
| **macOS · Apple Silicon** | The `.dmg` file | Open it, drag **Corint Desktop** into **Applications**, then launch the app. |
| **Windows · x64** | The `.exe` file | Run it, follow the setup instructions, then launch **Corint Desktop** from the Start menu. |

On Windows, keep your computer online during setup so it can install Microsoft Edge WebView2 if needed. If there is no installer for your computer, contact your administrator.

## Connect your account

### 1. Set your Corint Web address

1. Open **Preferences** from the Corint Desktop menu in the macOS menu bar or Windows system tray.
2. Enter your **Corint Web address**, such as `https://work.corint.ai`, or the address provided by your administrator.
3. Click **Save preferences**.

Use the address of your Corint workspace, not a link to an individual conversation. Changing this address disconnects the current account, so you will need to connect again.

<img src="assets/screenshots/preferences.png" alt="Preferences showing the Corint Web address, notification options, launch at login, updates, and language." width="420">

### 2. Authorize the desktop app

1. Click Cori, or choose **Open panel** from the application menu.
2. Click **Connect account**. An authorization page opens in your browser, and a code appears in the desktop panel.
3. Sign in in the browser and check that you are using the right account.
4. Click **Copy code** in the desktop panel, paste it into **Verification code** on the browser page, and click **Approve**.
5. Return to Corint Desktop. Your account name appears when the connection is ready.

Signing in to the website alone does not connect the desktop app; complete the approval step too. If the code expires, cancel the authorization in the panel and click **Connect account** again.

## Start a task

1. Hover over Cori and click **New task** (the pencil icon).
2. Describe what you want done. Use **+** to attach files if needed, and wait for uploads to finish.
3. Click **Send task** or press **Enter**. Use **Shift+Enter** for a new line.
4. The conversation opens in your browser after submission. Continue there to review results or answer questions.

For example: “Summarize this month's portfolio performance and highlight changes that need attention.”

<img src="assets/screenshots/new-task.png" alt="Cori with the task composer open, showing a sample request and the attachment and send buttons." width="360">

## Follow your tasks

Click Cori or choose **Open panel** to see your tasks. Select a status to filter the list, then click a conversation to open it in Corint Web.

| Status | What to do |
| --- | --- |
| **Pending** | Open the conversation to provide information or review a request. |
| **Running** | Check back as the task progresses. |
| **Done** | Open the conversation to read an unread result. |
| **Failed** | Open the conversation to review an unread error and decide what to do next. |
| **Cancelled** | Review a task you stopped. |

<img src="assets/screenshots/task-panel.png" alt="The task panel with Pending, Running, Done, Failed, and Cancelled filters and three sample conversations." width="360">

The screenshots above are interface previews with sample account and task data. Appearance may vary with your version and system theme.

- **Quick updates:** Click the **bell** under Cori to show or hide task cards. A card lets you open the conversation, send a **Follow up**, or **Stop task** while it is running.
- **Recent conversations:** Choose **Recents** in the panel. Use the **Open Corint** globe icon under Cori to return to your Web workspace.
- **Unread results:** Opening the panel does not mark a result as read. Read it in Corint Web, or choose **Mark all as read** in the panel to clear reminders. Questions and reviews still need your response in Corint Web.
- **Dismiss a reminder:** Use the **×** on a task card or conversation row to remove its reminder. This does not stop a running task; use **Stop task** for that.

## Make Cori work for you

In **Preferences**, choose your **Language**, enable **Launch at login**, or turn on **System notifications** to receive notifications while Cori is hidden. Use **Open system notification settings** to check your computer's notification permissions.

You can drag Cori to a convenient spot on your desktop. Use **Hide Cori** in the application menu to hide the companion and the same menu to show it again. Closing a panel or hiding Cori keeps the app running; choose **Quit Cori** to exit.

To update, choose **Check for updates** from the application menu. When the download is ready, click **Install and restart**. Enable **Update automatically** in Preferences to download updates in the background; you still choose when to install.

## Need help?

- **Cannot connect?** Check the address in Preferences and confirm that you can sign in at that address in your browser.
- **Still waiting for authorization?** Enter the code on the browser authorization page and click **Approve**. If it expired, start again from **Connect account**.
- **Wrong account?** Use **Disconnect account** in the panel, switch accounts in your browser, and connect again.
- **Asked to sign in again?** Reconnect your account. Unsent task text is kept on this device; review it and send it when you are ready.
- **No notification banners?** Check **System notifications**, your computer's notification permissions, and Do Not Disturb settings. When Cori is visible, use its bell and task cards for updates.
- **Cannot update?** Try **Check for updates** again, or download the installer from the [latest release](https://github.com/corintai/corint-desktop-releases/releases/latest).

If you still need help, share the error message and your app version with your administrator. The version is shown under **About Cori** in the application menu.
