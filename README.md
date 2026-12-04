# Find the First Break

A course funnel audit that asks about how your course gets sold, one question at a time, and stops after naming the first broken step.

## What it does

This course funnel audit asks about how your course gets sold, one question at a time, in order. When it finds the first step that's broken, it names that step and stops. You get one place to start.

Answer yes, no, or "I don't know." An "I don't know" counts as a no. If nothing is broken, it says so. It's up to 36 questions, fewer if it finds a broken step before the end. The verdict comes back in the conversation.

The questions come from Tom Libelt. Claude asks the questions. It didn't write them.

It runs inside Claude: chat, Cowork and Claude Code. This repository holds the plugin's files (the questions and instructions) so Anthropic's directory can install them. We receive nothing about you from that.

## How to add it

You need a paid Claude plan (Pro, Max, Ultra, Team or Enterprise).

In claude.ai or the Claude desktop app, open the plugins page (Customize, then Plugins), find "Find the First Break" in the directory and add it. In chat, connect its scorer under Connectors on the plugin's page. Cowork loads it the next time you start a task. Claude Code picks it up at your next session signed in to the same account; in a session that is already open, run `/reload-plugins`.

These steps work once the listing is live.

## How to use it

Start the audit with a request such as:

- "Audit my course funnel"
- "Why isn't my course selling?"
- "What's wrong with my course funnel?"

## What it sends and to whom

When the audit ends, Claude makes one scoring call to the scorer at mcp-claude.coursemarketinglab.com. Its only argument is your answers, sent as question numbers 1.1 to 9.4 marked yes, no or unknown, which Claude derives from your replies. The tool accepts no other arguments. Your own wording stays in Claude.

The scorer computes the result in memory, without calling any AI model, and returns it to Claude. It stores nothing. It has no database and no usage record. Nothing about your audit is saved by us, so there is no opt-out to offer and nothing of your audit for us to look up or delete.

Cloudflare hosts the scorer and processes ordinary network and protocol information, such as connecting IP address, request time, path, headers and standard connection messages, to deliver and protect it. For plugin calls, the connecting IP address can be Anthropic's rather than yours. We have not enabled request-body logging, and Workers logs and log export are off for the scorer.

Anthropic handles your conversation, your Claude account and the result shown there under its own privacy policy, retention and controls.

## Case-study link

The verdict ends with a link to one of two case studies on smartbrandmarketing.com; which one depends on the verdict section. The link carries the same fixed source labels for everyone (Claude, plugin, Find the First Break) and no answers, personal or session identifier. If you click it, that site receives ordinary browsing information under its own privacy policy. Your result is complete without clicking.

You can ask for the verdict without links. The verdict then leaves out the case-study link.

## Privacy

Privacy policy: https://coursemarketinglab.com/privacy-policy/claude/

Plugin page: https://coursemarketinglab.com/find-the-first-break/claude/

## Support

Email support@coursemarketinglab.com for support, privacy questions and security reports.

Copyright 2026 Tom Libelt. All rights reserved. See LICENSE.
