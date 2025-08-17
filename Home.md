# Clipboard History Manager – Wiki (Home)

Welcome! This wiki expands on setup, usage tips, and FAQs for the **Java‑only** Clipboard History Manager.

## Overview
A tiny clipboard utility that remembers your recent text snippets (default 10) and lets you quickly copy them again from a system tray menu. Everything runs locally; no network calls.

## Key Capabilities
- Java‑only (AWT/Swing), no external libraries
- System tray picker of recent items (newest first)
- Pause/Resume, Clear history
- Persistence to `~/.clipboard-history/history.txt`

## Quick Start
```bash
javac src/com/clipboard/*.java
java -cp src com.clipboard.Main
```
For JAR usage and CLI flags, see **Getting Started**.
