# Stratosphere Diagrams for Claude

Package version: **0.1.0-beta.6**.

Draw cloud architecture diagrams with Claude and keep them current. Claude creates and revises architecture diagrams, flowcharts, ERDs and C4 models in your Stratosphere workspace. Each one is saved as an editable diagram that you can open in the Stratosphere editor to review, change, share and export.

## What the plugin contains

- **A connection to the Stratosphere service.** One remote MCP server at `https://mcp.stratospherediagrams.app/mcp/v2`. You sign in to Stratosphere in your browser and approve access; the plugin holds no password, key or token.
- **A diagram workflow skill.** Instructions that tell Claude how to work with your diagrams: read the saved diagram before changing it, add to it without redrawing it, tidy the layout when asked, and give you the editor link.

The plugin has no local server, hooks or scripts, and runs nothing on your computer. It sends data to the Stratosphere service only: the diagrams Claude creates or edits when you ask, and requests to read your diagrams, folders and workspaces. It contacts no other service.

## Getting started

1. Install the plugin.
2. Connect Stratosphere. In Claude chat and Cowork, open the plugin's Connectors tab, select Connect, then sign in and approve access in the browser. In Claude Code, run `/mcp`, choose the Stratosphere server and sign in. In a managed organization, an administrator may need to enable the connector first.
3. Ask for a diagram.

Things to try:

- “Use Stratosphere to create an Azure architecture diagram with an App Service connected to Azure SQL. Save it in my personal workspace and give me the editor link.”
- “Add a Redis cache between the App Service and the database in that diagram.”
- “Tidy the layout of my order processing diagram.”

Claude reads the saved diagram before each change, so edits you make in the Stratosphere editor are kept. Some Claude surfaces show the diagram inline; every surface gets a link to the saved diagram.

## Accounts, limits and privacy

A Stratosphere account is required. The diagram limits of your plan and your workspace roles apply. Diagrams made through Claude do not use Stratosphere AI credits; your Claude subscription is separate. Diagrams stay private unless you share them in Stratosphere. You can disconnect Claude at any time from your Stratosphere account settings or from Claude's connector settings.

- Setup: https://stratospherediagrams.app/connect
- Privacy: https://stratospherediagrams.app/privacy
- Terms: https://stratospherediagrams.app/terms
- Support: https://stratospherediagrams.app/support or support@stratospherediagrams.app

## Install from source

To install from the public source repository instead of a directory listing:

```sh
claude plugin marketplace add Stratosphere-Diagrams/plugins
claude plugin install stratosphere-diagrams@stratosphere-diagrams-beta
```

From a checkout of that repository, `claude --plugin-dir ./claude` loads the plugin for one session without installing it. Installing the plugin does not connect an account; follow step 2 above.

## License

The package's manifests, configuration, skills and documentation are available
under the [MIT license](LICENSE). The Stratosphere icon has separate
[brand-asset terms](BRAND-ASSETS.md) permitting unchanged redistribution with
this package and display to identify the integration. Trademark rights are
reserved; no endorsement or directory approval is implied. This package does
not include or license the Stratosphere application, backend or hosted service.
