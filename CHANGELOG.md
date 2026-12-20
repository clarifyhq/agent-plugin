# Changelog

All notable changes to the Clarify plugin will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.2.4] - 2026-12-20

### Changed

- The Claude manifest sets a display name, so the directory shows "Clarify" instead of the lowercase install name.

## [2.2.3] - 2026-12-20

### Changed

- The Claude manifest uses the same icon as 2.2.0 again, and the extra icon copy is gone, so the plugin's images match the listed version.

## [2.2.2] - 2026-12-20

### Removed

- `.mcp.json`. Claude reads the MCP server from `.claude-plugin/plugin.json`, which already declares it.

### Changed

- `clarify-api` (1.1.2): request examples are plain HTTP requests instead of command-line calls.

## [2.2.1] - 2026-12-19

### Added

- `.mcp.json` with the Clarify MCP server, so Claude Code finds it at its default location. `mcp.json` stays for Agent Plugins clients.

### Changed

- The Claude manifest points at an icon in `.claude-plugin/`, where the Claude directory looks for it. The other manifests keep their icon.
- `clarify-api` (1.1.1): the curl examples no longer pipe their output into another command.
- The 2.2.0 entry below no longer names the icon's file.
- Version bumped to 2.2.1 across all plugin manifests (root, Claude, Cursor).

## [2.2.0] - 2026-12-18

### Added

- README section "Data sources, legal basis and opt-out": where workspace contact and company data comes from, Clarify's controller and processor roles under the DPA, and how a person can opt out.
- `references/opt-outs.md`: how to check a recipient for an email opt-out (`unsubscribed_at` in the person's `channel_metadata`) with `query-data`, and what to do when the check can't run.
- `outreach` checks every recipient for an opt-out before it drafts, and again on the draft campaign's recipients, leaves out anyone who opted out, and tells the user who and why.
- `meeting-followup` runs the same check before it drafts the follow-up email.
- `clarify-setup` opens the Clarify welcome card (`clarify-welcome`) right after the user connects Clarify, or when they ask what Clarify can do or how to get started. A conversation that opens with a task skips the card.
- Tool map: `publish-campaign` turns a campaign on, and `update-campaign` with `enabled: false` pauses it (#17846).
- Tool map: `prepare-email-image-upload` and `create-email-image-from-upload` host an image for an email or campaign body (#20983).
- `clarify-api`: lists `POST /objects/{object}/records/{id}/relationships/{field}` to link related records (#21535).

### Changed

- The plugin icon is now 512 × 512, up from 192 × 192.
- `add-comment` is now `create-or-update-comment`, which also edits a comment, with `delete-comment` to remove one, in the tool map, `meeting-followup`, and the OpenAI review test case (#17645, #17647).
- Tool map wording for updating a comment, reworded for the Claude directory review (#20816).
- Version bumped to 2.2.0 across all plugin manifests (root, Claude, Cursor).

## [2.1.0] - 2026-10-30

### Added

- OpenAI ChatGPT plugin directory manifest (`extensions.com.openai` in root plugin.json)
- OpenAI interface configuration with display name, descriptions, capabilities, and starter prompts
- Review test cases: 5 positive scenarios (daily brief, meeting prep, pipeline review, record updates, Lead Finder prospecting) and 3 negative scenarios (unauthorized send, unsupported payments, cross-workspace access)
- Publication metadata for OpenAI directory (US availability, release notes)
- Onboarding skill reference pointing to clarify-setup

### Changed

- Version bumped to 2.1.0 across all plugin manifests (root, Claude, Cursor) to supersede the existing ChatGPT listing (v2.0.0)
- OpenAI category changed to "Business & Operations" to match live listing
- OpenAI longDescription updated to match live ChatGPT listing text with added skills paragraph

## [1.2.0] - 2026-10-26

### Added

- Icon field in Claude manifest for Anthropic directory listing
- Privacy policy URL in Claude manifest (https://www.clarify.ai/privacy)
- Email disclosure in README (connector sends email only after user confirmation)

### Changed

- MCP transport type split: root `mcp.json` uses `streamable-http` for Agent Plugins schema compliance, Claude manifest uses inline `http` config for Anthropic directory
- README positioning from "AI-native CRM" to "full-stack CRM"

## [1.1.0] - 2026-10-16

### Added

- 9 GTM skills: `clarify-setup`, `daily-brief`, `prospect`, `research`, `meeting-prep`, `meeting-followup`, `outreach`, `pipeline-review`, and `clarify-api`
- Shared reference documentation: tool map, workspace profiling, and writing voice guidelines
- Claude Code manifest (.claude-plugin/plugin.json) for http MCP server
- Cursor manifest (.cursor-plugin/plugin.json) with display name and logo
- Marketplace manifest for single-click installation

## [1.0.0] - 2026-09-24

### Added

- Portable Agent Plugin: root `plugin.json` and `mcp.json`, works across Cursor, Claude Code, Cline, Codex, and other compatible clients
- Clarify MCP server pointing at hosted Streamable HTTP endpoint (https://api.clarify.ai/mcp)
- OAuth authentication with Clarify user login (no API key or client id to configure)
- Logo: Clarify official app mark
