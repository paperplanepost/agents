# Paper Plane Post for Claude

Postcards, letters, and Certified Mail, sent from chat.

Sending holiday cards to thirty people is mostly not writing. It's printing, addressing, stamping, and finding a mailbox.

With Paper Plane Post, you give Claude a photo, a few words, and your list of people. It drafts all thirty cards as one order. You open a link to paperplanepost.com, look through a print proof of every card and every address, and pay there once. We print them and mail them.

Claude never charges anything, and you don't need an account. Later, ask it whether the order was accepted for mailing and when the cards should arrive.

One order can hold up to 50 pieces, and they don't all have to match: a postcard to your aunt in Osaka, a thank-you letter to your neighbor, a lease notice to a tenant.

What you can send:

- Postcards from your own photo, with a handwritten-style note. 4x6 from the US to 194 countries; 6x9 within the US. From $3 in the US, $5 abroad, postage included.
- Letters written with Claude, or a PDF up to 11 pages, in black and white or color, mailed worldwide from the US. From $3.
- USPS Certified Mail for US letters, which gives you proof of mailing and delivery, with an optional electronic return receipt.
- Up to 50 pieces per order, mixing postcards and letters.

This package contains the Claude manifest, a remote MCP connection, a mail skill, and a `/paper-plane-post:postcard` command. The server exposes `create_mail_order` to create an unpaid order and read-only `get_mail_order` to display an existing order's link and inline button. The production endpoint is `https://api.paperplanepost.com/v1/mcp`, with no authentication.

## Install

In Claude Code:

```sh
/plugin install paper-plane-post --marketplace paperplanepost/agents
```

Then ask Claude to mail a postcard or a letter, or run `/paper-plane-post:postcard` with a photo attached or a public image URL.

## Build and upload

From the repository root, with Bun and `zip` installed:

```sh
bun tools/claude-package.ts
claude plugin validate claude --strict
```

The builder writes `dist/claude-plugin/paper-plane-post-<version>.zip` and prints its source digest. It includes only the manifest, icon, MCP configuration, this README, the license, the command, and the skill. Packaging tools, environment files, and test evidence stay outside the archive.

In a Claude client that supports private plugin uploads, open **Customize > Plugins > Add > Upload plugin** and choose the ZIP. Connect Paper Plane Post without authentication. Client menus and upload availability can differ. Keep one installation for the endpoint. A valid archive doesn't establish live-client compatibility or directory approval.

## Uploaded photos

The plugin makes postcards from public image URLs. For a photo uploaded to the chat, the skill points the person to https://paperplanepost.com to add it there. Creating a draft never charges or mails anything.

## Verify changes

Test a public image URL in a fresh Claude chat, and check that an uploaded photo is pointed to the website. Verify the website shows the supplied photo, exact note, and partial recipient fields without inventing missing details. Verify that the button opens the matching draft. Stop before payment and keep evidence private.

Without an image, ask for one without creating a draft. Requests for automatic charges or mailing must explain website checkout, and order-history requests must explain that lookup is unsupported.

Maintainers can build with `--dev` for the separately configured development endpoint. That artifact is named `paper-plane-post-dev`; it is not a production release.

[Plugin documentation](https://claude.com/docs/plugins/build) · [Support](https://paperplanepost.com/support) · [Privacy](https://paperplanepost.com/privacy) · [Terms](https://paperplanepost.com/terms)
