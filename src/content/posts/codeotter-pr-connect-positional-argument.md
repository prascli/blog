---
title: "CodeOtter pr and connect read the positional argument after flags"
description: "codeotter pr --model qwen2.5-coder 42 used to fetch a pull request named --model. CodeOtter PR #187 records the positional argument during the argv walk so both pr and connect use it whatever order flags appear."
pubDatetime: 2026-12-29T09:00:00+07:00
author: "Indra Prasetya"
category: "open-source"
tags:
  - CodeOtter
  - CLI
  - bug-fix
  - argument-parsing
  - open-source
featured: false
draft: false
---

This week's trending projects are dominated by AI agents and AI coding assistants. CodeOtter is one of them: an AI code review CLI and MCP server that scores pull requests and enforces merge gates. But an agent-driven CLI is only as reliable as its argument parser. If a flag can steal the positional argument, scripts and agents cannot drive the tool. That is exactly what broke in codeotter pr and connect, and what CodeOtter PR #187 fixes.

## The bug

`codeotter pr` takes one positional argument: a pull request number or URL. `codeotter connect` takes one: a remote URL. The argument check in `main()` already accepted one positional argument wherever it appeared in argv. But `pr` read `argv[1]` directly, and `connect` read `argv[1]` only when it did not start with a dash.

So:

- `codeotter pr --model qwen2.5-coder 42` fetched a pull request named `--model`, not #42.
- `codeotter connect --token <token> <url>` printed the saved connection and exited 0 instead of connecting.

A flag placed before the argument silently changed behavior. For a CLI meant to be scripted and driven by agents, that is a real defect.

## The fix

CodeOtter PR #187 records the positional argument while the check walks argv, and uses the recorded value in both commands. Now `pr` and `connect` read the positional argument wherever it appears, in either order.

The change is 2 files, 12 insertions, and 2 deletions. `tui/codeotter.ts` records the positional during the argv walk, and both `pr` and `connect` read it. `test/cli.test.ts` adds regression checks for a flag before the number, `pr --json` without a number, and `connect --token` before the URL.

Credit goes to dharmeshgurnani, the CodeOtter maintainer. This does not imply endorsement or recommendation.

## Why it matters

For an AI code review tool, CLI correctness is part of the product. Agents and scripts invoke `codeotter pr` and `codeotter connect` with flags and arguments in varying order. Parsing the positional argument reliably means the tool behaves the same whether a human or an agent types the command. The fix also keeps stdout clean for JSON output, so scripts can pipe results directly.

## The rule to carry

When a CLI accepts a positional argument, parse it once during the argv walk and hand the recorded value to each command. Do not let each command re-read argv by index. One recorded positional, many consumers.

<figure>
  <img src="/diagrams/codeotter-pr-connect-positional-argument-0.svg" alt="CLI invocation walks argv and records the positional argument; whether a flag appears before or after it, both pr and connect use the recorded value and reach the remote." width="690" height="345" loading="lazy" decoding="async">
  <figcaption>The argv walk records the positional argument once; pr and connect both consume it.</figcaption>
</figure>

Sources checked on 29 December 2026: trendshift.io/weekly, github.com/trending, and dev.to/trending.
