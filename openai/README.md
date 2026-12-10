# Stratosphere Diagrams for ChatGPT and Codex

Package version: **0.1.0-beta.6**.

Start with your agent. Create and revise architecture diagrams, flowcharts, ERDs and C4 models, then open the same saved diagram in Stratosphere to review, edit and share.

This is an **unreleased beta package**, not an approved or published directory listing. Its OAuth endpoint must be deployed and pass client acceptance before public installation is offered. See the parent distribution README and the setup page for current availability when testing this source checkout.

The native Codex-format package has `.codex-plugin/plugin.json`, `.mcp.json`, a diagram workflow skill and brand assets. This format supports the shared ChatGPT/Codex directory. Its MCP configuration declares browser OAuth with dynamic client registration and diagram read/write scopes. It runs no local server or lifecycle hooks. Account authorization happens through the remote MCP service; the package contains no credentials. A Stratosphere account is required. Existing diagram limits and workspace permissions apply. External-agent creation does not use Stratosphere AI credits; the provider's charges are separate.

The square 512 × 512 `assets/icon.png` is used for both the directory logo and composer icon. The wide `assets/logo.png` wordmark is retained for other brand uses and must not be selected as a directory icon.

## Development installation

Use the `openai/` directory from a checkout of the plugin distribution repository as the package root. Include its hidden `.codex-plugin/` and `.mcp.json` files when creating a ZIP. Follow the host's [current plugin testing flow](https://developers.openai.com/plugins/deploy/connect-chatgpt) to load the package, then connect the Stratosphere MCP service. Complete sign-in and consent in the browser. Do not paste credentials into a conversation. Test ChatGPT and Codex independently; installation and preview support vary by surface.

Try: “Use Stratosphere to create an Azure architecture diagram with an App Service connected to Azure SQL. Save it in my personal workspace and show me the diagram and its editor link.”

Follow with: “Add a queue for background jobs to that diagram.” The skill reads the saved revision before updating it. Supported MCP Apps hosts can display a private preview; other hosts receive an editor link. No public sharing is enabled by installation.

Setup: https://stratospherediagrams.app/connect

Privacy: https://stratospherediagrams.app/privacy

Terms: https://stratospherediagrams.app/terms

Support: support@stratospherediagrams.app

Directory review remains pending. Local validation is not evidence of a working hosted OAuth connection or a directory approval.

## License

The package's manifests, configuration, skills and documentation are available
under the [MIT license](LICENSE). The Stratosphere logo and icon have separate
[brand-asset terms](BRAND-ASSETS.md) permitting unchanged redistribution with
this package and display to identify the integration. Trademark rights are
reserved; no endorsement or directory approval is implied. This package does
not include or license the Stratosphere application, backend or hosted service.
