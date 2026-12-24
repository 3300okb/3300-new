<script lang="ts">
export const metadata = {
  updateDate: '2026/12/24',
}
</script>

<script setup lang="ts">
import ArticleHeader from '@/components/ArticleHeader.vue'
import PreCodes from '@/components/PreCodes.vue'
import CopyCode from '@/components/CopyCode.vue'
</script>

<template>
  <ArticleHeader title="hooks" :update-date="metadata.updateDate" />

  <PreCodes>
    <pre><b class="t01">~/.claude/settings.json</b></pre>
    <pre><code><CopyCode top>{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "bash ~/.claude/hooks/claude-hooks.sh",
            "onFailure": "block"
          }
        ]
      }
    ],
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          { "type": "command", "command": "bash ~/.claude/hooks/claude-hooks.sh" }
        ]
      }
    ],
    "Stop": [
      {
        "hooks": [
          { "type": "command", "command": "bash ~/.claude/hooks/claude-hooks.sh" }
        ]
      }
    ]
  }
}</CopyCode></code></pre>

    <pre><b class="t01">~/.claude/hooks/claude-hooks.sh</b></pre>
    <pre><code><CopyCode top>#!/usr/bin/env bash

INPUT=$(cat)

# JSON から値を取り出す共通ヘルパー（python3 で安全にパース）
json() {
  echo "$INPUT" | python3 -c "import json,sys; d=json.load(sys.stdin); print($1)" 2>/dev/null
}

deny() {
  python3 -c "import json,sys; print(json.dumps({'hookSpecificOutput':{'hookEventName':'PreToolUse','permissionDecision':'deny','permissionDecisionReason':sys.argv[1]}}, ensure_ascii=False))" "$1"
  exit 0
}

# 自動承認してよいコマンド（先頭一致）。連結・置換・リダイレクトを含むものは対象外
SAFE=(
  "npm run check" "npm run lint" "npm run build" "npm run fix"
  "npm run typecheck" "npm test" "npm run test"
  "npm run index:generate" "npm run _stylelint"
  "npx stylelint" "npx prettier" "npx tsc"
  "git status" "git diff" "git log" "git worktree add"
)
is_safe() {
  case "$1" in *[\;\&amp;\|\`\$\&lt;\>]* | *$'\n'*) return 1 ;; esac
  for p in "${SAFE[@]}"; do
    case "$1" in "$p" | "$p "*) return 0 ;; esac
  done
  return 1
}

EVENT=$(json "d.get('hook_event_name','')")

case "$EVENT" in
  # ── ツール実行直前：危険コマンド拒否 / commit 前チェック / 安全コマンド自動承認 ──
  PreToolUse)
    COMMAND=$(json "d.get('tool_input',{}).get('command','')")
    [ -z "$COMMAND" ] &amp;&amp; exit 0

    # git の検査用に、サブコマンド前のグローバルオプション（-C &lt;dir>・-c k=v・--no-pager 等）を除いた形
    GCMD=$(printf '%s' "$COMMAND" | sed -E 's/git(([[:space:]]+-[Cc][[:space:]]+[^[:space:]]+)|([[:space:]]+--?[a-zA-Z][^[:space:]]*))*[[:space:]]+(push|add|commit)/git \4/g')

    # 自動ブロック（policies/security.md と対応）。それ以外の rm -r 等は通常の承認フローに任せる
    # force push は +refspec（git push origin +branch）と短縮フラグの結合（-fu 等）も含む
    if printf '%s' "$GCMD" | grep -qE 'git[[:space:]]+push([[:space:]][^;&amp;|]*)?[[:space:]]((--force|--force-with-lease|-[a-zA-Z]*f[a-zA-Z]*)([[:space:]=;&amp;|)]|$)|\+[^[:space:]])'; then
      deny "force push は禁止です (policies/security.md)"
    fi
    if printf '%s' "$GCMD" | grep -qE 'git[[:space:]]+push[[:space:]]+[^;&amp;|]*[[:space:]:+](refs/heads/)?(main|master)([[:space:];&amp;|)]|$)'; then
      deny "main/master への直接 push は禁止です。PR を作成してください (policies/security.md)"
    fi
    # refspec を省いた push（git push / git push origin）は、main/master 上なら同じく拒否
    PUSH=$(printf '%s' "$GCMD" | grep -oE 'git[[:space:]]+push([[:space:]]+[^;&amp;|[:space:]]+)*' | head -1)
    if [ -n "$PUSH" ] &amp;&amp; ! printf '%s' "$PUSH" | grep -q -- '--tags' \
      &amp;&amp; [ "$(printf '%s' "$PUSH" | awk '{n=0; for(i=3;i&lt;=NF;i++) if($i !~ /^-/) n++; print n}')" -le 1 ]; then
      # git -C &lt;dir> push は、cwd ではなく &lt;dir> 側のブランチで判定する
      REPO=$(printf '%s' "$INPUT" | python3 -c '
import json, os, re, sys
d = json.load(sys.stdin)
p = d.get("cwd") or "."
m = re.search(r"git((?:\s+(?:-[Cc]\s+\S+|--?[a-zA-Z]\S*))*)\s+push", d["tool_input"]["command"])
for v in re.findall(r"\s-C\s+(\S+)", m.group(1) if m else ""):
    p = os.path.join(p, os.path.expanduser(os.path.expandvars(v.strip("\"\x27"))))
print(p)' 2>/dev/null)
      case "$(git -C "${REPO:-.}" symbolic-ref --short -q HEAD 2>/dev/null)" in
        main|master) deny "main/master への直接 push は禁止です。PR を作成してください (policies/security.md)" ;;
      esac
    fi
    # .env.example など共有用の雛形は対象外
    if printf '%s' "$GCMD" | sed -E 's/\.env\.(example|sample|template)//g' | grep -qE '(git[[:space:]]+add|git[[:space:]]+commit)[^|;&amp;]*\.env([[:space:];&amp;|).]|$)'; then
      deny ".env を stage / commit しないでください (policies/security.md)"
    fi
    if printf '%s' "$COMMAND" | grep -qE 'rm[[:space:]]+(-[a-zA-Z]*[rR][a-zA-Z]*|--recursive)([[:space:]]+[^;&amp;|[:space:]]+)*[[:space:]]+["'\'']?(/|~|\$HOME|\$\{HOME\})/?\*?["'\'']?([[:space:];&amp;|)]|$)'; then
      deny "/・~・\$HOME を対象にした再帰削除は禁止です (policies/security.md)"
    fi
    if printf '%s' "$COMMAND" | grep -qiE 'drop[[:space:]]+(table|database)'; then
      deny "DROP TABLE / DATABASE は禁止です (policies/security.md)"
    fi

    # git commit 前に品質チェック（check スクリプトを持つプロジェクトでのみ実行）
    # グローバルフックなので、package.json に check が無いリポジトリでは誤爆させない
    # git add ... &amp;&amp; git commit のような連結も対象にする
    if printf '%s' "$GCMD" | grep -qE '(^|[;&amp;|][[:space:]]*)git[[:space:]]+commit([[:space:]]|$)'; then
      if [ -f package.json ] &amp;&amp; grep -qE '"check"[[:space:]]*:' package.json; then
        if ! npm run check >/dev/null 2>&amp;1; then
          deny "npm run check が失敗しています。修正してからコミットしてください。"
        fi
      fi
    fi

    if is_safe "$COMMAND"; then
      echo '{"hookSpecificOutput":{"hookEventName":"PreToolUse","permissionDecision":"allow","permissionDecisionReason":"安全なコマンドを自動承認しました"}}'
    fi
    ;;

  # ── ファイル編集直後：JS/TS/Vue を Prettier で整形 ──
  PostToolUse)
    FILE=$(json "d.get('tool_input',{}).get('file_path','')")
    [ -z "$FILE" ] &amp;&amp; exit 0
    if echo "$FILE" | grep -qE '\.(ts|tsx|js|jsx|vue)$'; then
      npx prettier --write "$FILE" >/dev/null 2>&amp;1
      echo "✨ フォーマット完了: $FILE"
    fi
    ;;

  # ── 応答終了時：完了ゲート → Slack 通知 ──
  # 未コミットの変更があるのに check が落ちていたら、止めずに修正を続けさせる（exit 2 + stderr）。
  # 続行させるのは 1 回だけ（stop_hook_active が True の 2 回目は止める）。
  Stop)
    CWD=$(json "d.get('cwd','')")
    [ -n "$CWD" ] &amp;&amp; cd "$CWD"
    STATUS="✅"
    if [ -f package.json ] &amp;&amp; grep -qE '"check"[[:space:]]*:' package.json \
      &amp;&amp; [ -n "$(git status --porcelain 2>/dev/null)" ]; then
      if ! npm run check >/dev/null 2>&amp;1; then
        if [ "$(json "d.get('stop_hook_active', False)")" != "True" ]; then
          echo "npm run check が失敗しています。原因を直して再実行してから終えてください。直せない場合は、何が残っているかを報告して終えてください。" >&amp;2
          exit 2
        fi
        STATUS="⚠️ check 未通過のまま"
      fi
    fi

    WEBHOOK_FILE="$HOME/.claude/slack-webhook"
    [ -f "$WEBHOOK_FILE" ] || exit 0
    # バックグラウンド処理（長いテストなど）が残っている間の Stop は、完了ではなく待機中として知らせる
    LABEL="作業完了"
    if [ "$(json "bool(d.get('background_tasks'))")" = "True" ]; then
      STATUS="⏳"
      LABEL="バックグラウンド処理の待機中"
    fi
    MESSAGE=$(json "str(d.get('last_assistant_message','') or '')[:100]")
    # 本文に " や改行が含まれても壊れないよう、JSON は python で組み立てる
    PAYLOAD=$(python3 -c "import json,sys; print(json.dumps({'text': sys.argv[1] + ' Claude ' + sys.argv[2] + ': ' + sys.argv[3]}, ensure_ascii=False))" "$STATUS" "$LABEL" "$MESSAGE")
    curl -s -X POST "$(cat "$WEBHOOK_FILE")" \
      -H "Content-Type: application/json" \
      -d "$PAYLOAD" >/dev/null
    ;;
esac

exit 0</CopyCode></code></pre>

    <pre><b class="t01">~/.codex/config.toml</b></pre>
    <pre><code><CopyCode top>[[hooks.PreToolUse]]
matcher = "Bash"

[[hooks.PreToolUse.hooks]]
type = "command"
command = "bash ~/.codex/hooks/codex-hooks.sh"
statusMessage = "Bash コマンドを検査中"

[[hooks.PermissionRequest]]
matcher = "Bash"

[[hooks.PermissionRequest.hooks]]
type = "command"
command = "bash ~/.codex/hooks/codex-hooks.sh"
statusMessage = "安全コマンドを自動承認中"

[[hooks.PostToolUse]]
matcher = "apply_patch|Edit|Write"

[[hooks.PostToolUse.hooks]]
type = "command"
command = "bash ~/.codex/hooks/codex-hooks.sh"
statusMessage = "Prettier で整形中"

[[hooks.Stop]]

[[hooks.Stop.hooks]]
type = "command"
command = "bash ~/.codex/hooks/codex-hooks.sh"</CopyCode></code></pre>

    <pre><b class="t01">~/.codex/hooks/codex-hooks.sh</b></pre>
    <pre><code><CopyCode top>#!/usr/bin/env bash

INPUT=$(cat)

# JSON から値を取り出す共通ヘルパー（python3 で安全にパース）
json() {
  echo "$INPUT" | python3 -c "import json,sys; d=json.load(sys.stdin); print($1)" 2>/dev/null
}

deny() {
  python3 -c "import json,sys; print(json.dumps({'hookSpecificOutput':{'hookEventName':'PreToolUse','permissionDecision':'deny','permissionDecisionReason':sys.argv[1]}}, ensure_ascii=False))" "$1"
  exit 0
}

# 自動承認してよいコマンド（先頭一致）。連結・置換・リダイレクトを含むものは対象外
SAFE=(
  "npm run check" "npm run lint" "npm run build" "npm run fix"
  "npm run typecheck" "npm test" "npm run test"
  "npm run index:generate" "npm run _stylelint"
  "npx stylelint" "npx prettier" "npx tsc"
  "git status" "git diff" "git log" "git worktree add"
)
is_safe() {
  case "$1" in *[\;\&amp;\|\`\$\&lt;\>]* | *$'\n'*) return 1 ;; esac
  for p in "${SAFE[@]}"; do
    case "$1" in "$p" | "$p "*) return 0 ;; esac
  done
  return 1
}

EVENT=$(json "d.get('hook_event_name','')")

case "$EVENT" in
  # ── ツール実行直前：危険コマンド拒否 / commit 前チェック ──
  PreToolUse)
    COMMAND=$(json "d.get('tool_input',{}).get('command','')")
    [ -z "$COMMAND" ] &amp;&amp; exit 0

    # git の検査用に、サブコマンド前のグローバルオプション（-C &lt;dir>・-c k=v・--no-pager 等）を除いた形
    GCMD=$(printf '%s' "$COMMAND" | sed -E 's/git(([[:space:]]+-[Cc][[:space:]]+[^[:space:]]+)|([[:space:]]+--?[a-zA-Z][^[:space:]]*))*[[:space:]]+(push|add|commit)/git \4/g')

    # 自動ブロック（policies/security.md と対応）。それ以外の rm -r 等は通常の承認フローに任せる
    # force push は +refspec（git push origin +branch）と短縮フラグの結合（-fu 等）も含む
    if printf '%s' "$GCMD" | grep -qE 'git[[:space:]]+push([[:space:]][^;&amp;|]*)?[[:space:]]((--force|--force-with-lease|-[a-zA-Z]*f[a-zA-Z]*)([[:space:]=;&amp;|)]|$)|\+[^[:space:]])'; then
      deny "force push は禁止です (policies/security.md)"
    fi
    if printf '%s' "$GCMD" | grep -qE 'git[[:space:]]+push[[:space:]]+[^;&amp;|]*[[:space:]:+](refs/heads/)?(main|master)([[:space:];&amp;|)]|$)'; then
      deny "main/master への直接 push は禁止です。PR を作成してください (policies/security.md)"
    fi
    # refspec を省いた push（git push / git push origin）は、main/master 上なら同じく拒否
    PUSH=$(printf '%s' "$GCMD" | grep -oE 'git[[:space:]]+push([[:space:]]+[^;&amp;|[:space:]]+)*' | head -1)
    if [ -n "$PUSH" ] &amp;&amp; ! printf '%s' "$PUSH" | grep -q -- '--tags' \
      &amp;&amp; [ "$(printf '%s' "$PUSH" | awk '{n=0; for(i=3;i&lt;=NF;i++) if($i !~ /^-/) n++; print n}')" -le 1 ]; then
      # git -C &lt;dir> push は、cwd ではなく &lt;dir> 側のブランチで判定する
      REPO=$(printf '%s' "$INPUT" | python3 -c '
import json, os, re, sys
d = json.load(sys.stdin)
p = d.get("cwd") or "."
m = re.search(r"git((?:\s+(?:-[Cc]\s+\S+|--?[a-zA-Z]\S*))*)\s+push", d["tool_input"]["command"])
for v in re.findall(r"\s-C\s+(\S+)", m.group(1) if m else ""):
    p = os.path.join(p, os.path.expanduser(os.path.expandvars(v.strip("\"\x27"))))
print(p)' 2>/dev/null)
      case "$(git -C "${REPO:-.}" symbolic-ref --short -q HEAD 2>/dev/null)" in
        main|master) deny "main/master への直接 push は禁止です。PR を作成してください (policies/security.md)" ;;
      esac
    fi
    # .env.example など共有用の雛形は対象外
    if printf '%s' "$GCMD" | sed -E 's/\.env\.(example|sample|template)//g' | grep -qE '(git[[:space:]]+add|git[[:space:]]+commit)[^|;&amp;]*\.env([[:space:];&amp;|).]|$)'; then
      deny ".env を stage / commit しないでください (policies/security.md)"
    fi
    if printf '%s' "$COMMAND" | grep -qE 'rm[[:space:]]+(-[a-zA-Z]*[rR][a-zA-Z]*|--recursive)([[:space:]]+[^;&amp;|[:space:]]+)*[[:space:]]+["'\'']?(/|~|\$HOME|\$\{HOME\})/?\*?["'\'']?([[:space:];&amp;|)]|$)'; then
      deny "/・~・\$HOME を対象にした再帰削除は禁止です (policies/security.md)"
    fi
    if printf '%s' "$COMMAND" | grep -qiE 'drop[[:space:]]+(table|database)'; then
      deny "DROP TABLE / DATABASE は禁止です (policies/security.md)"
    fi

    # git commit 前に品質チェック（check スクリプトを持つプロジェクトでのみ実行）
    # グローバルフックなので、package.json に check が無いリポジトリでは誤爆させない
    # git add ... &amp;&amp; git commit のような連結も対象にする
    if printf '%s' "$GCMD" | grep -qE '(^|[;&amp;|][[:space:]]*)git[[:space:]]+commit([[:space:]]|$)'; then
      if [ -f package.json ] &amp;&amp; grep -qE '"check"[[:space:]]*:' package.json; then
        if ! npm run check >/dev/null 2>&amp;1; then
          deny "npm run check が失敗しています。修正してからコミットしてください。"
        fi
      fi
    fi
    ;;

  # ── 承認要求時：安全コマンドを自動承認（プロンプトをスキップ） ──
  PermissionRequest)
    COMMAND=$(json "d.get('tool_input',{}).get('command','')")
    if is_safe "$COMMAND"; then
      echo '{"hookSpecificOutput":{"hookEventName":"PermissionRequest","decision":{"behavior":"allow"}}}'
    fi
    ;;

  # ── ファイル編集直後：JS/TS/Vue を Prettier で整形 ──
  PostToolUse)
    # apply_patch は tool_input.command にパッチ全体が入るので対象パスを抽出。
    # file_path を持つツール（MCP 等）にも対応。
    FILES=$(echo "$INPUT" | python3 -c "
import json,re,sys
d = json.load(sys.stdin)
ti = d.get('tool_input',{})
files = []
if ti.get('file_path'):
    files.append(ti['file_path'])
for m in re.finditer(r'^\*\*\* (?:Add|Update) File: (.+)$', ti.get('command',''), re.M):
    files.append(m.group(1).strip())
for f in files:
    print(f)
" 2>/dev/null)
    [ -z "$FILES" ] &amp;&amp; exit 0
    CWD=$(json "d.get('cwd','')")
    while IFS= read -r FILE; do
      if echo "$FILE" | grep -qE '\.(ts|tsx|js|jsx|vue)$'; then
        case "$FILE" in
          /*) ;;
          *) FILE="$CWD/$FILE" ;;
        esac
        npx prettier --write "$FILE" >/dev/null 2>&amp;1
        echo "✨ フォーマット完了: $FILE"
      fi
    done &lt;&lt;&lt; "$FILES"
    ;;

  # ── 応答終了時：完了ゲート → Slack 通知 ──
  # 未コミットの変更があるのに check が落ちていたら、止めずに修正を続けさせる（exit 2 + stderr）。
  # 続行させるのは 1 回だけ（stop_hook_active が True の 2 回目は止める）。
  Stop)
    CWD=$(json "d.get('cwd','')")
    [ -n "$CWD" ] &amp;&amp; cd "$CWD"
    STATUS="✅"
    if [ -f package.json ] &amp;&amp; grep -qE '"check"[[:space:]]*:' package.json \
      &amp;&amp; [ -n "$(git status --porcelain 2>/dev/null)" ]; then
      if ! npm run check >/dev/null 2>&amp;1; then
        if [ "$(json "d.get('stop_hook_active', False)")" != "True" ]; then
          echo "npm run check が失敗しています。原因を直して再実行してから終えてください。直せない場合は、何が残っているかを報告して終えてください。" >&amp;2
          exit 2
        fi
        STATUS="⚠️ check 未通過のまま"
      fi
    fi

    # Stop は exit 0 時に stdout へ JSON が必須（プレーンテキスト・空出力は不可）
    WEBHOOK_FILE="$HOME/.codex/slack-webhook"
    [ -f "$WEBHOOK_FILE" ] || WEBHOOK_FILE="$HOME/.claude/slack-webhook"
    if [ -f "$WEBHOOK_FILE" ]; then
      MESSAGE=$(json "str(d.get('last_assistant_message','') or '')[:100]")
      PAYLOAD=$(python3 -c "import json,sys; print(json.dumps({'text': sys.argv[1] + ' Codex 作業完了: ' + sys.argv[2]}, ensure_ascii=False))" "$STATUS" "$MESSAGE")
      curl -s -X POST "$(cat "$WEBHOOK_FILE")" \
        -H "Content-Type: application/json" \
        -d "$PAYLOAD" >/dev/null
    fi
    echo '{}'
    exit 0
    ;;
esac

exit 0</CopyCode></code></pre>
  </PreCodes>
</template>
