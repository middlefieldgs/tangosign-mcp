# TangoSign MCP connector

**E-signing your AI agent can run.** Your agent gets the PDF ready and says where the signature goes. You read the exact file and sign it yourself. Your agent picks up the sealed copy.

For founders, freelancers, consultants and small teams who already work in Claude, ChatGPT or another agent and sign their own contracts, NDAs and client agreements, without paying for a seat on a big e-signature tool.

> **This repository holds no code.** TangoSign is a hosted connector (a remote MCP server). There is nothing to install or run. This page says what it does and how to connect.

- **Connector address:** `https://tangosign.com/mcp` (streamable HTTP)
- **Sign-in:** OAuth, with your own TangoSign account, in your browser. The connection can prepare documents. It can't sign.
- **Website:** [tangosign.com](https://tangosign.com)
- **For agents:** [llms.txt](https://tangosign.com/llms.txt) · [setup steps written for an agent](https://tangosign.com/start.md) · [connector card](https://tangosign.com/.well-known/mcp.json)

## How it works

1. You ask your agent to get something signed: "Sign the NDA Dana sent over, then send it back to her."
2. Your agent sends the PDF to TangoSign and says where your signature, name, title and date go. TangoSign returns an approval link and a picture of each marked page, so the agent can check the placement.
3. You open the link, sign in, read the document exactly as it will be signed, and click Sign.
4. TangoSign stamps your signature, adds a certificate page, seals the file so any later change shows, and records it. Your agent collects the signed PDF.

Other people can sign the same document. Your agent lists them, you review and click Send, and each gets an emailed link and signs in their browser. They don't need an account or an agent.

## What your agent can't do

- Sign, approve or send. Only the signer can, signed in, in their own browser.
- See, upload or download a signature image. No tool accepts or returns one.
- Change a file after it was sent. An approval covers one exact file.

## Connect

**Claude** (web, desktop and phone apps): open [TangoSign in Claude's connector directory](https://claude.ai/directory/tangosign) and click Connect.

**ChatGPT:** on [chatgpt.com/plugins](https://chatgpt.com/plugins), choose **+**, then **Add custom MCP server**. Paste `https://tangosign.com/mcp`, choose OAuth, and create it. Step by step: [tangosign.com/connect/chatgpt](https://tangosign.com/connect/chatgpt).

**Claude Code:**

```sh
claude mcp add --transport http tangosign https://tangosign.com/mcp
```

**Codex:**

```sh
codex mcp add tangosign --url https://tangosign.com/mcp
codex mcp login tangosign
```

**Any other agent:** add `https://tangosign.com/mcp` as a remote connector with OAuth sign-in. Or tell it: "Read tangosign.com/llms.txt and help me sign this."

The first time the connector is used, TangoSign opens in your browser so you can sign in (Google, or a code sent to your email) and allow it.

## Tools

| Tool | What it does |
|---|---|
| `get_setup` | Check the signer's setup and what TangoSign can do |
| `request_signature` | Ask for a signature on a PDF |
| `upload_file_part` | Add a PDF to a request in parts, through the connector |
| `get_request` | Check a signing request |
| `get_signed_document` | Fetch the signed PDF |
| `list_requests` | List signing requests |
| `cancel_request` | Withdraw a signing request |
| `verify_document` | Check a PDF against the record |
| `get_help` | Read how TangoSign works |
| `set_company_label` | Set the company shown next to a signing address |
| `remind_signer` | Remind a signer who hasn't signed |
| `change_signer` | Ask to have someone else sign in a signer's place |
| `set_signer_name` | Change the name the person signs as |
| `report_unmet_request` | Tell TangoSign about something it can't do |
| `start_adding_signing_as` | Start adding an address the person signs as |
| `remove_signing_as` | Remove an address the person signs as |
| `delete_signature` | Delete the person's stored signature |
| `close_account` | Start closing the signer's account |

## Price

Signing your own documents is free, however many you sign. Each new account gets 25 signatures from other people free. After that, each other person who signs costs 10 cents, from credits you buy ahead, $10 for 100. A decline or a no-show costs nothing. Details: [tangosign.com/pricing](https://tangosign.com/pricing).

## Help

Questions: [tangosign.com/faq](https://tangosign.com/faq) · Contact: [tangosign.com/contact](https://tangosign.com/contact) · Check a signed file: [tangosign.com/verify](https://tangosign.com/verify)
