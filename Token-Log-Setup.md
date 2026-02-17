# Token Log & PID Tracking Setup

`agent-watch wait` uses hooks to reliably detect sub-agent completion. **The PID hook is required for robust behavior** -- without it, `wait` falls back to JSONL staleness (5 minutes of inactivity = presumed dead), which gives false positives when an agent is alive but idle (e.g. long tool execution, slow model response, waiting on an API).

## How it works

`wait` checks three signals in order:

1. **Token log** -- instant detection via `~/.claude/subagent-tokens.log` (written by `subagent-stop` hook)
2. **PID liveness** -- checks if the Claude process is still running via `kill -0` (PID recorded by `subagent-start` hook)
3. **JSONL staleness** -- fallback: no activity for 5 minutes = presumed dead

> **Why PID tracking matters:** Claude Code doesn't hold a file descriptor open to the JSONL -- it appends entries as events happen. Between events, the file is untouched. An agent doing a 10-minute compilation will have a stale JSONL but a live process. Only PID tracking correctly identifies this as "still running".

## Setup

### 1. Create hook scripts

Create `~/.claude/hooks/` directory and add two scripts:

```bash
mkdir -p ~/.claude/hooks
```

#### `~/.claude/hooks/subagent-start.sh`

Records the Claude process PID when a sub-agent starts.

```bash
#!/bin/bash
INPUT=$(cat)
AGENT_ID=$(echo "$INPUT" | jq -r '.agent_id // ""')

if [[ -n "$AGENT_ID" ]]; then
    PID_DIR=~/.claude/.agent-pids
    mkdir -p "$PID_DIR"
    echo "$PPID" > "$PID_DIR/$AGENT_ID"
fi

exit 0
```

#### `~/.claude/hooks/subagent-stop.sh`

Logs token usage and cleans up the PID file when a sub-agent finishes.

```bash
#!/bin/bash
INPUT=$(cat)

AGENT_TYPE=$(echo "$INPUT" | jq -r '.agent_type // "Sub-Agent"')
AGENT_ID=$(echo "$INPUT" | jq -r '.agent_id // "unknown"')
TRANSCRIPT=$(echo "$INPUT" | jq -r '.agent_transcript_path // ""')
TRANSCRIPT="${TRANSCRIPT/#\~/$HOME}"

# Calculate token usage from transcript
TOKEN_STATS=""
TOTAL_TOKENS=0

if [[ -f "$TRANSCRIPT" ]]; then
    USAGE_DATA=$(jq -s '
        [.[] | select(.type == "assistant") | .message.usage // empty] | last // {}
    ' "$TRANSCRIPT" 2>/dev/null)

    INPUT_TOKENS=$(echo "$USAGE_DATA" | jq -r '.input_tokens // 0')
    OUTPUT_TOKENS=$(echo "$USAGE_DATA" | jq -r '.output_tokens // 0')
    CACHE_READ=$(echo "$USAGE_DATA" | jq -r '.cache_read_input_tokens // 0')
    CACHE_CREATE=$(echo "$USAGE_DATA" | jq -r '.cache_creation_input_tokens // 0')

    TOTAL_INPUT=$((INPUT_TOKENS + CACHE_READ + CACHE_CREATE))
    TOTAL_TOKENS=$((TOTAL_INPUT + OUTPUT_TOKENS))
    CACHE_TOKENS=$((CACHE_READ + CACHE_CREATE))

    TOKEN_STATS="${TOTAL_TOKENS} tokens (in:${TOTAL_INPUT} out:${OUTPUT_TOKENS} cached:${CACHE_TOKENS})"
fi

# Clean up PID file
rm -f ~/.claude/.agent-pids/"$AGENT_ID"

# Log token stats
if [[ -n "$TOKEN_STATS" ]]; then
    LOG_ENTRY="[$(date '+%H:%M:%S')] $AGENT_TYPE ($AGENT_ID): $TOKEN_STATS"
    echo "$LOG_ENTRY" >> ~/.claude/subagent-tokens.log

    # Output as systemMessage (shows in Claude Code UI)
    jq -n --arg msg "[$AGENT_TYPE] $TOKEN_STATS" '{"systemMessage": $msg}'
fi
```

#### Make them executable

```bash
chmod +x ~/.claude/hooks/subagent-start.sh ~/.claude/hooks/subagent-stop.sh
```

### 2. Register hooks in settings.json

Add the `SubagentStart` and `SubagentStop` entries to `~/.claude/settings.json` under the `hooks` key:

```json
{
  "hooks": {
    "SubagentStart": [
      {
        "hooks": [
          {
            "command": "~/.claude/hooks/subagent-start.sh",
            "type": "command"
          }
        ]
      }
    ],
    "SubagentStop": [
      {
        "hooks": [
          {
            "command": "~/.claude/hooks/subagent-stop.sh",
            "type": "command"
          }
        ]
      }
    ]
  }
}
```

If you already have a `hooks` key in your `settings.json`, merge the `SubagentStart` and `SubagentStop` entries into it.

> **Note:** Use the full absolute path to the hook scripts (e.g. `/Users/you/.claude/hooks/subagent-stop.sh`) if `~` expansion doesn't work in your environment.

## Agent PIDs

When a sub-agent starts, the `subagent-start` hook writes the Claude process PID to `~/.claude/.agent-pids/<agent_id>`. This allows `agent-watch wait` to check process liveness directly via `kill -0`.

```
~/.claude/.agent-pids/
  a287c4b     <-- contains PID of the claude process running this agent
  ab6684d
```

The `subagent-stop` hook cleans up the PID file when the agent finishes. If the process crashes without running the stop hook, `wait` detects the dead PID and moves on.

## Token log format

Each line in `~/.claude/subagent-tokens.log`:

```
[HH:MM:SS] agent_type (agent_id): N tokens (in:N out:N cached:N)
```

Example:

```
[14:32:10] general-purpose (a287c4b): 48990 tokens (in:48989 out:1 cached:48988)
[14:33:05] Bash (ab6684d): 5980 tokens (in:5979 out:1 cached:5978)
```

The `systemMessage` output from the stop hook also displays token usage inline in the Claude Code UI after each sub-agent completes.

## Verifying

Launch a sub-agent from Claude Code, then check:

```bash
# PID file created while agent is running
ls ~/.claude/.agent-pids/

# Token log entry after agent finishes
tail -1 ~/.claude/subagent-tokens.log

# wait now detects completion instantly
agent-watch wait <agent_id>
```
