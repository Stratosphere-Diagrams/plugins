# Stratosphere Diagrams for Claude

Package version: **0.1.0-beta.2**.

Start with your agent. Create and revise architecture diagrams, flowcharts, ERDs and C4 models in your Stratosphere workspace, then use the existing visual editor to review, edit and share them.

This is an **unreleased beta package**, not an approved or published directory listing. Its OAuth endpoint must be deployed and pass client acceptance before public installation is offered. The package bundles a remote MCP connection and a diagram workflow skill. It has no local server, executable hooks or terminal-only components.

## Development installation

From a checkout of the plugin distribution repository:

```sh
claude plugin validate ./claude
claude --plugin-dir ./claude
```

For an isolated beta test profile, add this checkout as a local marketplace:

```sh
claude plugin marketplace add .
claude plugin install stratosphere-diagrams@stratosphere-diagrams-beta
```

Once the beta source repository is public, the equivalent remote marketplace
installation is:

```sh
claude plugin marketplace add jdiekman/stratosphere-diagrams-plugins
claude plugin install stratosphere-diagrams@stratosphere-diagrams-beta
```

This source-beta path is separate from directory approval and production OAuth
activation.

These commands install the package in that profile; they do not prove that the
hosted connector is ready. Check the [setup page](https://stratospherediagrams.app/connect)
for current availability before connecting. Directory installation instructions
will be added after an approved listing exists.

In Claude chat and Cowork, importing a supported plugin does not itself authorize its connector. Add or connect Stratosphere from the plugin's Connectors tab and complete browser sign-in and consent. For a managed organization, an administrator may need to enable the connector first. Claude Code and hosted Claude callbacks need separate acceptance tests.

A Stratosphere account is required. Existing diagram limits and workspace roles apply. External-agent creation does not consume Stratosphere AI credits; your Claude subscription is separate. Never put a password, connection key or token in chat or in the package.

Try: “Use Stratosphere to create an Azure architecture diagram with an App Service connected to Azure SQL. Save it in my personal workspace and show me the diagram and its editor link.” Then ask for a meaningful change. The workflow reads the saved revision before updating it. Preview support varies by Claude surface; a saved editor link remains the fallback. Diagrams stay private unless separately shared through Stratosphere.

Setup: https://stratospherediagrams.app/connect

Privacy: https://stratospherediagrams.app/privacy

Terms: https://stratospherediagrams.app/terms

Support: support@stratospherediagrams.app

Directory review remains pending. The marketplace and plugin can be tested locally; source availability does not imply a working hosted connection.

## License

The package's manifests, configuration, skills and documentation are available
under the [MIT license](LICENSE). The Stratosphere logo and icon have separate
[brand-asset terms](BRAND-ASSETS.md) permitting unchanged redistribution with
this package and display to identify the integration. Trademark rights are
reserved; no endorsement or directory approval is implied. This package does
not include or license the Stratosphere application, backend or hosted service.
