# Jira Integration

<div align="center">
 <img src="https://github.com/scifisatan/zen-tab/blob/master/public/popup.png" alt="popup" />
</div>

You can configure Jira directly in the extension popup:

1. Open the extension by clicking the Zen Tab icon in your browser
2. Fill in:
   - **API Token**
   - **Jira Domain** (e.g. `yourcompany.atlassian.net`)
   - **Work Email** (your Jira login)
   - **JQL Query** (default provided)
3. Click **Test JQL Query** to preview your tasks
4. Click **Save Settings**

> 🛡️ **Note:** Your settings are stored securely in your browser and never leave your device.

> 🔐 We're currently using [unscoped Jira API keys](https://id.atlassian.com/manage-profile/security/api-tokens) and will soon migrate to **OAuth-based scoped access** for improved security and control.