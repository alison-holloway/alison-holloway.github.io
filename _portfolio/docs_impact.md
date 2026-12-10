---
title: "docs-impact: Keeping Help Content in Step with the Product"
layout: portfolio_item
product: docs-impact (in rag-cli)
doc_type: AI Workflow / MCP Server
date: '2026-12-10'
date_completed: 'December 2026'
section: ai
tools:
- MCP Python SDK
- Claude Code
- GitHub Actions
- Python
- ChromaDB
- Markdown
- Git
doc_url: https://github.com/alison-holloway/rag-cli/tree/main/docs_impact
excerpt: "An MCP server and AI workflow that notices when a product change affects the help content, finds the affected sections, and drafts updates for a person to approve. Tested on six real product changes: it found 8 of 8 affected sections."
---

## Overview

Help content falls behind the product. A developer adds an option, changes a default or renames a button, and the article that mentions it is now wrong. The hard part isn't writing the update. It's knowing which article to update, after every change, across hundreds of articles.

docs-impact automates the noticing and the first draft, and keeps a person in charge of what changes. When a product change lands on a branch or pull request, an AI agent finds the doc sections it affects, explains why, and drafts an update for each. A person approves, rejects or edits every draft. Nothing is applied until it's approved.

I designed it, wrote the brief, made the design decisions and ran the tests, working with Claude Code as the developer. It's built into my [RAG CLI](/portfolio/rag_cli_project/) project, so it was tested against real product code and real docs. The code and a full write-up, including every review file from the tests, are on GitHub.

## Architecture

The core is an **MCP server**. MCP, the Model Context Protocol, is an open standard for giving AI agents tools: a server offers named actions, and any AI app (the client) can connect and use them.

<img src="/assets/excalidraw/docs-impact-architecture.svg" alt="Two clients, Claude Code and a GitHub Action, use one MCP server. Its read tools read the docs; its propose tools write a review file. A person approves, and docs-impact-apply makes a new branch. No tool edits a doc." style="max-width:100%;background:#fff;padding:1rem;border-radius:8px;">

The server offers six tools. Three read the docs: list the sections, get one section, and search by meaning. Three propose: start a review, propose an update to one section, and write a summary. **There is no tool that edits a doc.** Proposals go to a review file, and a person decides.

Two clients use the same server, unchanged: Claude Code on my machine, through a `/docs-impact` command, and Claude Code in a GitHub Action that runs on every pull request that changes product code.

## Design Decisions

**The server is the policy.** An agent can only do what its tools allow. A prompt that says "don't edit the docs" is a request; a missing edit tool is a guarantee.

**The server quotes the doc.** When the agent proposes an update, it sends only the new text. The server records the current text itself, so a proposal can never misquote the doc.

**Applying is a script, not a tool.** A person runs `docs-impact-apply` to apply the approved proposals. If applying were an MCP tool, any connected agent could call it, and the approval step would mean nothing.

**Doc changes get their own branch.** Approved updates are committed on a new branch started from `main`, never stacked on the product branch. A proposal whose section has changed since it was written is skipped, not forced in.

**Two kinds of search.** Semantic search finds sections by meaning, but in testing it missed passing mentions, such as a code comment that said "instead of 5". So the agent also searches for the exact old text, and judges each match.

**Three modes per doc.** Customer-facing help (`review` mode) changes only through approved proposals, and a hook blocks direct edits. Developer READMEs (`check` mode) are reviewed, but can still be updated as features are built. A `direct` mode keeps the old behaviour.

## Workflow

<img src="/assets/excalidraw/docs-impact-workflow.svg" alt="Six steps: a developer changes the product; the agent reads the diff, finds the sections and proposes updates; a person reviews and applies them on a new branch from main." style="max-width:100%;background:#fff;padding:1rem;border-radius:8px;">

The review file is plain Markdown. For each proposal it shows the current text, the proposed text, a reason and a confidence level. The reviewer changes `pending` to `approved` or `rejected`, and can rewrite the proposed text before approving.

On GitHub, the same review is posted as a comment on the pull request. The workflow has the least access it needs: it can read code and comment, nothing more. Claude can't edit files, commit or push, and a plain script, not Claude, posts the comment. The first run took 3 minutes 48 seconds end to end and cost $0.19 in API usage.

## Results

I tested it on six real product changes: a new CLI option, a changed default, a renamed web UI label, an internal refactor, a security change, and a code fix to match the docs. For five of them I wrote an answer key first, then ran the check in a fresh session that saw only the code diff.

| Measure | Result |
|---|---|
| Sections that needed an update, found | 8 of 8 |
| Changes needing no update, correctly left alone | 2 of 2 |
| Debatable extra proposals | 1 |
| Misses | 1: a screenshot showing an old label |

**The tests changed the design.** Exact-text search became a required step after semantic search missed a passing mention. Doc branches started from `main` after the first version stacked them on the product branch. `check` mode came from a README that described a renamed setting but wasn't in scope. And the security test showed that confidence ratings are the agent's opinion: the low-confidence proposal was the one most clearly needed, so reviewers should read the reason, not the rating.

## Taking It to a Company

The core carries over; the edges change.

<img src="/assets/excalidraw/docs-impact-company.svg" alt="In a company, triggers from code changes, planning and support feed a hosted docs-impact MCP server, which reads the help centre platform, searches a hosted index, and proposes draft revisions to a review queue. Guard rails surround it." style="max-width:100%;background:#fff;padding:1rem;border-radius:8px;">

- **Triggers** come from existing MCP servers: pull requests from GitHub, the intent behind a change from the issue tracker, and questions an AI support agent couldn't answer.
- **Content** comes from the help centre platform's API, including the snippets an AI support agent answers from, with a hosted search index that does exact matching as well as semantic search.
- **Proposals** become draft revisions in the help centre's own editor, so writers review where they already work. Agents draft; writers publish.
- **Guard rails**: single sign-on, scoped tokens, an audit log of every proposal, and metrics.

I'd roll it out in three phases: a comment-only pilot on one product area, then draft revisions in the help centre, then wider triggers, including scheduled audits for drift that a change-based check can't see. The measures that matter: time from a change merging to the article being updated, how many proposals are accepted as written, edited or rejected, misses found later, and support questions traced to stale docs.
