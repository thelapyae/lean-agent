# Lean Agent

Set up Codex or Claude Code to read UI text first, use local OCR and models where they fit, and verify the actual result. Lean Agent adapts its setup to your hardware and adds a short policy to your existing agent instructions.

## Install

```sh
npx skills add thelapyae/lean-agent --skill lean-agent -g -a codex claude-code
```

Use `-a codex` or `-a claude-code` to install for just one agent. Open a new session and ask:

> Run Lean Agent setup on this computer.

Setup reuses working tools and installs missing Ponytail, Graphify, and a suitable local model on supported hosts. Local runtime and model downloads use disk space, and some platforms require their normal installer approval. Setup verifies the components it can run and reports any blockers.

## How it works

- Read page text or accessibility data first. For image text, run OCR on the machine and clean up temporary screenshots after the read.
- Use Ponytail in full mode, targeted search for small lookups, and Graphify for architecture or repeated navigation.
- Give a local worker bounded drafting tasks. The lead agent reviews the diff and runs verification. Hosted workers are optional.
- Check the remote, local checkout and published version when relevant. Exercise the user-facing result when it is accessible.

[Read the skill](skills/lean-agent/SKILL.md) and its [setup guide](skills/lean-agent/references/setup.md) for commands and platform details.
