# Browser interface

> **Not included in v1:** The ULP Web application and HTTP API are planned features, preserved for development and internal testing only. Future availability depends on user demand. The instructions below describe that parked work, not functionality in the CLI/MCP release. This does not affect the static documentation website.


The optional ULP web server lets you browse saved queries, edit ad-hoc SQL, inspect results, and export data from a browser. It is separate from this documentation website.

```powershell
ulp --web
```

Follow the startup configuration prompts for the listener and authentication. HTTPS and local access are the normal starting point. HTTP is an explicit opt-in, not a safe default for credentials or sensitive data. Keep the server account's data access restricted, and do not expose an unrestricted SQL editor publicly.

<!-- Screenshot placeholder: Query library folders and saved-query editor. -->
<!-- Screenshot placeholder: ad-hoc editor and expanded result grid. -->

Use saved queries for repeatable workflows and ad-hoc SQL for temporary investigations. Built-in AI Chat is also experimental, unpublished and parked on a separate branch. Run `ulp --help-web` for the complete command reference. See [browser workflows](../user-interface.md#work-in-the-browser) and [security](../security.md#web-interface-security).
