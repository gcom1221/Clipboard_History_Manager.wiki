# Getting Started

## Requirements
- Java 17+ (tested with Java 24)
- Desktop environment with a system tray (if unavailable, app still runs headless)

## Install & Run
### From Source
```bash
javac src/com/clipboard/*.java
java -cp src com.clipboard.Main
```

### As a JAR
```bash
jar --create --file ClipboardHistory.jar -C src .
java -jar ClipboardHistory.jar
```

## Configuration (CLI Flags)
- `--max=NUMBER` — keep up to NUMBER non‑pinned items (default: 10)
- `--store="PATH"` — custom persistence file (default: `~/.clipboard-history/history.txt`)
- `--paused` — start with capture paused

**Examples**
```bash
java -cp src com.clipboard.Main --max=20 --store="~/.clipboard-history/history.txt"
java -jar ClipboardHistory.jar --paused
```

## Usage Tips
- Click the tray icon to view recent items (newest first).
- Click an item to copy it back to your clipboard.
- Use Pause/Resume when handling sensitive content.
