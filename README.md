# Stratosphere Diagrams plugins

Start with your agent. Create and revise architecture diagrams, flowcharts,
ERDs and C4 models in a Stratosphere workspace, then open the same saved diagram
in the visual editor to review, edit and share.

**Source packages, version 0.1.0-beta.9.** The Claude plugin is published in the
Claude plugin directory: in Claude, open Plugins and search for Stratosphere
Diagrams. You can also install from this repository, as described below. Adding
a package does not connect an account; see the
[setup page](https://stratospherediagrams.app/connect) for the connection steps.

## Packages

- [`claude/`](claude/): Claude plugin, remote MCP connector configuration and
  diagram workflow skill for Claude chat, Cowork and Claude Code.
- [`openai/`](openai/): native Codex-format plugin for the shared ChatGPT/Codex
  directory, with diagram workflow skill and remote OAuth MCP configuration.
- [`.claude-plugin/marketplace.json`](.claude-plugin/marketplace.json): a
  first-party beta marketplace pointing only to the Claude package.

These packages contain no local server, executable hooks, credentials or
Stratosphere application/backend source. Authentication and diagram operations
are performed by the separately hosted Stratosphere service.

Version `0.1.0-beta.9` declares the Claude plugin's listing icon in its manifest. Version `0.1.0-beta.8` adds discovery keywords and support, documentation and terms links to the Claude plugin's manifest for its directory listing. Version `0.1.0-beta.7` removes web addresses from the diagram workflow skills and the Claude package's brand notice, and removes installation commands and words about sign-in details from the Claude package's README, because the Claude plugin directory's wording check does not allow them there. Version `0.1.0-beta.6` rewrites the Claude package's README as a plain description of what the plugin contains, what it sends and how to connect, and adds a layout tidy step to both diagram workflow skills, using the service's `tidy-diagram` tool. Version `0.1.0-beta.5` describes the Claude package's icon in words in its licence and brand notices, because the Claude plugin directory does not allow a bundled image's path to be written out in package text. Version `0.1.0-beta.4` updated the diagram workflow skill and listing description to match the production service: additions use the dedicated `add-diagram-elements` tool, board deletion and complete resets stay in the web app, and connector legends are derived from connector types. Version `0.1.0-beta.3` moved the Claude plugin's icon into the package's manifest folder and removed the unused wordmark from the Claude package, as the Claude plugin directory requires. The OpenAI package still uses the square 512 × 512 icon as its directory logo and composer icon and keeps the wide wordmark for other brand uses.

## Local development installation

In a checkout of this repository, validate the Claude package and marketplace:

```sh
claude plugin validate ./claude
claude plugin validate .
claude --plugin-dir ./claude
```

To test marketplace installation, use a separate Claude test profile:

```sh
claude plugin marketplace add .
claude plugin install stratosphere-diagrams@stratosphere-diagrams-beta
```

You can add the public GitHub marketplace instead of the local checkout:

```sh
claude plugin marketplace add Stratosphere-Diagrams/plugins
claude plugin install stratosphere-diagrams@stratosphere-diagrams-beta
```

These commands update that profile. They demonstrate package installation,
not remote account authorization. Follow [the Claude package guide](claude/README.md)
for the connection steps.

For ChatGPT/Codex, use [`openai/`](openai/README.md) as the package root and
include its hidden `.codex-plugin/` and `.mcp.json` files when creating a ZIP.
Follow the host's current development installation flow.

## Accounts, permissions and privacy

A Stratosphere account is required. Existing plan diagram limits and workspace
permissions apply. Creating diagrams through an external agent does not consume
Stratosphere AI credits; the agent provider's charges are separate. Complete
sign-in and consent in the browser, never by putting credentials into chat.
Private diagrams remain private unless separately shared in Stratosphere.
Inline previews depend on the host; saved editor links are the fallback.

- [Setup and availability](https://stratospherediagrams.app/connect)
- [Support](https://stratospherediagrams.app/support)
- [Privacy](https://stratospherediagrams.app/privacy)
- [Terms](https://stratospherediagrams.app/terms)
- Support email: support@stratospherediagrams.app

## License

Plugin manifests, configuration, skills and documentation are available under
the [MIT license](LICENSE). Stratosphere logo/icon files have separate
[brand-asset terms](BRAND-ASSETS.md): unchanged redistribution with the package
and display identifying the integration are allowed, while branding and
trademark rights remain reserved. No endorsement or directory approval is implied.
These permissions do not license the application, backend or hosted service.
