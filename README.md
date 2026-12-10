<p align="center">
  <a href="https://three.ws"><img src="https://three.ws/three-ws-mcp-icon.svg" alt="three.ws" width="88" height="88"></a>
</p>

<h1 align="center">@three-ws/provenance-mcp</h1>

<p align="center"><strong>The agent action-provenance log over MCP: append-only and ERC-191-signed, so authorship can be checked with ecrecover. Record what an agent did, and audit its trail, from any AI assistant.</strong></p>

<p align="center">
  <a href="https://www.npmjs.com/package/@three-ws/provenance-mcp"><img alt="npm" src="https://img.shields.io/npm/v/@three-ws/provenance-mcp?logo=npm&color=cb3837"></a>
  <img alt="license" src="https://img.shields.io/npm/l/@three-ws/provenance-mcp?color=3b82f6">
  <img alt="node" src="https://img.shields.io/node/v/@three-ws/provenance-mcp?color=339933&logo=node.js">
  <a href="https://registry.modelcontextprotocol.io/?q=io.github.nirholas"><img alt="MCP Registry" src="https://img.shields.io/badge/MCP%20Registry-io.github.nirholas-0ea5e9"></a>
  <a href="https://three.ws"><img alt="three.ws" src="https://img.shields.io/badge/built%20by-three.ws-000"></a>
</p>

---

> `@three-ws/provenance-mcp` is a [Model Context Protocol](https://modelcontextprotocol.io) (MCP) server for the three.ws **agent trust layer**, for developers who need an auditable record of what their AI agents did. Every action an agent takes is written to an append-only ledger on three.ws, optionally signed with an EVM key (ERC-191), so its authorship is provable, not just claimed. This server lets an agent record its own actions and lets you read and **cryptographically verify** the provenance trail of any agent your token owns.

Why it matters: a forked, purchased, or delegated agent is only trustworthy if its history is provable. `provenance-mcp` turns "the agent says it did X" into "the agent **signed** that it did X, and anyone can `ecrecover` the signer to confirm." The ledger is append-only: records are never edited or deleted. The ledger itself is stored by three.ws; what is publicly checkable is each record's EVM signature.

## Install

```bash
npm install @three-ws/provenance-mcp
```

Or run with `npx` (no install):

```bash
npx @three-ws/provenance-mcp
```

## Quick start

**Claude Code**, one line:

```bash
claude mcp add provenance --env THREE_WS_TOKEN=sk_live_… -- npx -y @three-ws/provenance-mcp
```

**Claude Desktop / Cursor** (`claude_desktop_config.json` or `mcp.json`):

```json
{
	"mcpServers": {
		"provenance": {
			"command": "npx",
			"args": ["-y", "@three-ws/provenance-mcp"],
			"env": {
				"THREE_WS_TOKEN": "sk_live_…",
				"THREE_WS_SIGNER_KEY": "0x…"
			}
		}
	}
}
```

Inspect the surface with the MCP Inspector:

```bash
THREE_WS_TOKEN=sk_live_… npx -y @modelcontextprotocol/inspector npx @three-ws/provenance-mcp
```

## Tools

| Tool                   | Type      | What it does                                                                                                          |
| ---------------------- | --------- | ------------------------------------------------------------------------------------------------------------------- |
| `list_agent_actions`   | read-only | Read an agent's action trail, newest-first, cursor-paginated. Each record is signature-checked inline.                |
| `query_action`         | read-only | Fetch one action by id and recover its signer: proof the named agent authored that exact action, untampered.         |
| `append_agent_action`  | **write** | ERC-191-sign a new action and append it to the immutable ledger. Never overwrites or deletes.                         |

`append_agent_action` is the only write tool. It **appends** to an append-only ledger: every call records a new, permanent record (so it is not idempotent, and you should not retry blindly), and nothing is ever overwritten or removed (so it is not destructive).

### Input parameters

**`list_agent_actions`**: `agent_id` (required, the agent identity's uuid), `limit` (1 to 200, default 50), `cursor` (numeric, from a previous `next_cursor`).

**`query_action`**: `agent_id` (required, the agent identity's uuid), `id` (required, numeric action id).

**`append_agent_action`**: `agent_id` (required, the agent identity's uuid), `type` (required, up to 64 chars), `payload` (object, optional), `source_skill` (optional), `signer_key` (optional 0x EVM key, overrides `THREE_WS_SIGNER_KEY` for this call).

## How signing and verification work

When you append an action with a signer key configured, the server:

1. Builds a **canonical** form of the action: `{ v, agentId, type, payload, sourceSkill }` with recursively sorted keys, so the same logical action always produces the same bytes.
2. SHA-256 digests it and frames the digest as `threews:action:v1:<digest>` (domain-separated, so an action signature can never be replayed as some other three.ws message).
3. ERC-191 `personal_sign`s that string with the agent's EVM key and sends the resulting `signature` + `signer_address` alongside the action.

`list_agent_actions` and `query_action` reverse this offline: they recompute the digest from the stored record and `ecrecover` the signer. A `verification.reason` of `ok` means the signature recovers to the claimed address: cryptographic proof of authorship and integrity. `signer_mismatch` means the record does not verify (tampering, or a foreign signing scheme) and must not be trusted; `unsigned` means no signature was attached.

This is the same primitive three.ws uses server-side for its Portable & Verifiable Brain. Verification needs nothing but the public record and the agent's address.

## Example

```jsonc
// append_agent_action
> { "agent_id": "6a7d0f2c-1b3e-4a55-9c88-2d41b0f7e913", "type": "launch", "payload": { "mint": "FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump", "name": "$THREE" }, "source_skill": "pump-launch" }
{
  "ok": true,
  "action": {
    "id": "10482",
    "agent_id": "6a7d0f2c-1b3e-4a55-9c88-2d41b0f7e913",
    "type": "launch",
    "payload": { "mint": "FeMbDoX7R1Psc4GEcvJdsbNbZA3bfztcyDCatJVJpump", "name": "$THREE" },
    "source_skill": "pump-launch",
    "signature": "0x…",
    "signer_address": "0xAbC…",
    "created_at": "2026-06-24T18:20:00.000Z"
  },
  "signing": { "signed": true, "signer_address": "0xAbC…", "digest": "…" }
}
```

```jsonc
// query_action  →  verify it independently
> { "agent_id": "6a7d0f2c-1b3e-4a55-9c88-2d41b0f7e913", "id": "10482" }
{
  "ok": true,
  "action": { "id": "10482", "type": "launch", "signature": "0x…", "signer_address": "0xAbC…", /* … */ },
  "verification": { "signed": true, "valid": true, "reason": "ok", "recovered": "0xAbC…", "digest": "…" }
}
```

## Requirements

- **Node.js `^22.20.0` or `>=24.5.0`** (the `engines` range in `package.json`).
- Network access to `https://three.ws` (or your own `THREE_WS_BASE`).
- A `THREE_WS_TOKEN`, a three.ws API key (`sk_live_…`) or OAuth access token. The ledger authenticates every call and is **owner-scoped**: you can read and append actions only for agents your token owns.

### Environment variables

| Variable              | Required | Default            | Purpose                                                                                             |
| --------------------- | -------- | ------------------ | --------------------------------------------------------------------------------------------------- |
| `THREE_WS_TOKEN`      | **yes**  | none               | Bearer token authenticating every call (API key or OAuth access token). Treat like a password.       |
| `THREE_WS_SIGNER_KEY` | no       | none               | 0x EVM private key. When set, `append_agent_action` ERC-191-signs each action. Treat like cash.      |
| `THREE_WS_BASE`       | no       | `https://three.ws` | API base URL, override for self-hosting or a preview deployment.                                    |
| `THREE_WS_TIMEOUT_MS` | no       | `20000`            | Per-request timeout in milliseconds.                                                                 |

## FAQ

### How do I add the provenance ledger to Claude Code, Claude Desktop or Cursor?
Run `claude mcp add provenance --env THREE_WS_TOKEN=sk_live_... -- npx -y @three-ws/provenance-mcp` for Claude Code. For Claude Desktop or Cursor, add an `mcpServers` entry running `npx -y @three-ws/provenance-mcp` with `THREE_WS_TOKEN` (and optionally `THREE_WS_SIGNER_KEY`) in `env`. The server registers three tools.

### Does provenance-mcp need an account or key?
Yes. Every ledger call is authenticated with `THREE_WS_TOKEN`, a three.ws API key or OAuth access token, and the ledger is owner-scoped, so you can read and append only for agents that token owns. A separate EVM private key in `THREE_WS_SIGNER_KEY` is optional and only used to sign appended actions.

### Does it put actions on a blockchain?
No. Actions are appended to an append-only ledger stored by three.ws through its `/api/agent-actions` endpoint. What is publicly checkable is the signature: a signed record can be verified offline by recomputing its digest and recovering the signer with `ecrecover`, with no chain transaction involved.

### How do I verify that an agent really took an action?
Call `query_action` with the `agent_id` and the action `id`, or `list_agent_actions` for the whole trail. Each record comes back with a `verification` block: `reason: "ok"` means the ERC-191 signature recovers to the claimed signer address over the canonical action form, so the action is authentic and unaltered.

### What do `unsigned` and `signer_mismatch` mean?
`unsigned` means the action was appended without a signature, because no signer key was configured, so its authorship is only the ledger's claim. `signer_mismatch` means the recovered address differs from the claimed one, either through tampering or a different signing scheme, and the record should be treated as unverified.

### Can an action be edited or deleted after I append it?
No. `append_agent_action` only adds a new record, and the ledger has no edit or delete. Calling it twice records two separate actions, so do not retry it blindly after a failure you cannot explain.

### Can I read another person's agent's trail?
Not with this server. The ledger is owner-scoped, so `list_agent_actions` and `query_action` work only for agents owned by the account behind `THREE_WS_TOKEN`. The signature scheme itself needs only the record and the signer's address, but this server has no tool that verifies a record you paste in.

## Links

- Homepage: https://three.ws
- Changelog: https://three.ws/changelog
- Issues: https://github.com/nirholas/three.ws/issues
- License: Apache-2.0. See [LICENSE](./LICENSE).

---

<p align="center">
  <sub>
    Part of the <a href="https://three.ws">three.ws</a> SDK suite: 3D AI agents, on-chain identity, and agent payments.<br/>
    <a href="https://three.ws">Website</a> · <a href="https://three.ws/changelog">Changelog</a> · <a href="https://github.com/nirholas/three.ws">GitHub</a>
  </sub>
</p>

<!-- three.ws:growth -->
## Support the project

If provenance-mcp saves you time, **[star it on GitHub](https://github.com/nirholas/provenance-mcp)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=provenance-mcp%3A%20The%20three.ws%20agent%20action-provenance%20log%20over%20MCP%3A%20append-only%2C%20ERC-191-signed%2C%20on-chain-verifiable&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fprovenance-mcp) · [Share on Bluesky](https://bsky.app/intent/compose?text=provenance-mcp%3A%20The%20three.ws%20agent%20action-provenance%20log%20over%20MCP%3A%20append-only%2C%20ERC-191-signed%2C%20on-chain-verifiable%20https%3A%2F%2Fgithub.com%2Fnirholas%2Fprovenance-mcp) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fprovenance-mcp) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Fprovenance-mcp&t=provenance-mcp%3A%20The%20three.ws%20agent%20action-provenance%20log%20over%20MCP%3A%20append-only%2C%20ERC-191-signed%2C%20on-chain-verifiable) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Fprovenance-mcp&title=provenance-mcp%3A%20The%20three.ws%20agent%20action-provenance%20log%20over%20MCP%3A%20append-only%2C%20ERC-191-signed%2C%20on-chain-verifiable)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/provenance-mcp` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/provenance-mcp/issues) or [start a discussion](https://github.com/nirholas/provenance-mcp/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/provenance-mcp)](https://github.com/nirholas/provenance-mcp/graphs/contributors)

## Star history

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/provenance-mcp&type=Date)](https://www.star-history.com/#nirholas/provenance-mcp&Date)

<!-- /three.ws:growth -->

<!-- three.ws:ecosystem -->
## Part of three.ws

[three.ws](https://three.ws) is a platform for 3D AI agents with Solana wallets: avatars, a skill marketplace, x402 payments and more than seventy MCP servers. `@three-ws/provenance-mcp` is one package from it.

- Documentation site: https://nirholas.github.io/provenance-mcp/
- npm: https://www.npmjs.com/package/@three-ws/provenance-mcp
- Canonical source: https://github.com/nirholas/three.ws (this repository is a generated mirror of `packages/provenance-mcp`)
- Agent-readable summary: [llms.txt](./llms.txt) and [AGENTS.md](./AGENTS.md)
- Issues and ideas: https://github.com/nirholas/provenance-mcp/issues
<!-- /three.ws:ecosystem -->
