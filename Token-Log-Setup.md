# Token Log & PID Tracking Setup

`agent-watch wait` uses two optional hooks to detect sub-agent completion faster and more reliably than JSONL staleness alone. Without these hooks, `wait` falls back to checking if the agent's JSONL file hasn't been modified for 5 minutes.

## How it works

When configured, `wait` checks three signals in order:

1. **Token log** -- instant detection via `~/.claude/subagent-tokens.log` (written by `subagent-stop` hook)
2. **PID liveness** -- checks if the Claude process is still running (PID recorded by `subagent-start` hook)
3. **JSONL staleness** -- fallback: no activity for 5 minutes = presumed dead

## Setup

Create two hook scripts in `~/.claude/hooks/`:

### 1. `subagent-start.sh`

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

### 2. `subagent-stop.sh`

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

### Make them executable

```bash
chmod +x ~/.claude/hooks/subagent-start.sh ~/.claude/hooks/subagent-stop.sh
```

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
