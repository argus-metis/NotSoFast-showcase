# NotSoFast

NotSoFast is a browser extension project focused on consumer protection in e-commerce.

It is designed to help users spot manipulative purchase-pressure patterns such as:

- countdown timers
- artificial scarcity messages
- urgency-driven wording
- misleading coupon prompts

## Status

Active project.

The implementation repository is currently private. This public repository exists to document the project direction, goals, and visible progress without publishing the source code.

## Project Goal

NotSoFast aims to warn users when a shopping page appears to use dark-pattern tactics that pressure people into rushed purchases.

The goal is cautious, evidence-based warnings such as:

> This countdown timer may be creating artificial urgency.

Not accusations such as:

> This store is fraudulent.

## MVP Scope

Current focus:

- detect countdown-style timers
- identify timers that may reset or change suspiciously
- flag urgency language
- detect scarcity phrasing
- inspect whether browser-side state may be influencing timer behavior

Out of scope for the current version:

- historical price tracking
- large-scale scraping
- AI classification
- reputation databases
- scam verdicts

## Product Direction

High-level architecture:

- browser extension (Manifest V3)
- content script DOM scanning
- heuristic detection engine
- local rule database
- in-page warning overlay

No backend is required for the initial release.

## Why This Exists

Dark patterns are often subtle enough to pass as ordinary marketing, while still pushing users into fast decisions.

This project focuses on practical, local, explainable detection rather than black-box scoring.

## Roadmap

Near term:

- improve duplicate suppression in alerts
- strengthen timer-state analysis
- add more controlled test pages
- improve site compatibility

Later:

- optional user-triggered deeper validation workflows
- optional crowdsourced pattern reporting
- optional rule updates

## Screenshots

Screenshots and demo assets can be added here over time.

Suggested future additions:

- popup view
- in-page overlay view
- examples of timer and scarcity warnings

## Repository Note

This repository is intentionally source-light.

It is a public project page for visibility and documentation.
The working codebase is maintained separately in a private repository.
