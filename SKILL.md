---
name: telegram-publisher
description: This skill should be used when the user asks to "发布到 Telegram", "发送到 Telegram", "post to Telegram", "schedule Telegram message", "定时发布 Telegram", or needs Telegram Web publishing with text/images and scheduled delivery.
---

# Telegram Publisher

Automates publishing content to Telegram channels, groups, or personal chats using browser automation with proper formatting preservation.

## Quick Start

Basic usage:
```
发布到 Telegram: [你的内容]
```

With file attachment:
```
发布到 Telegram: [你的内容]
附件: /path/to/file.pdf
```

## ⚡ Fast Track (Recommended)

**For scheduled messages** - Use this optimized 3-step flow:

```bash
# 1. Open scheduled channel (loads session automatically)
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled

# 2. Wait 2 seconds and input content
sleep 2
REF=$(agent-browser snapshot -i | grep 'textbox "Broadcast"' | grep -o '@e[0-9]*')
agent-browser click $REF
agent-browser eval "(function() {
const message = \`<b>Your Title</b>

Your content here...

<b>Links:</b>
<a href=\"URL\">Link Text</a>\`;
const box = document.querySelector('[contenteditable=\"true\"]');
if (box) {
    box.innerHTML = message.replace(/\\n/g, '<br>');
    box.dispatchEvent(new Event('input', { bubbles: true }));
    return 'OK';
}
return 'Failed';
})()"

# 3. Press Enter → Select date (7 days later) → Confirm
agent-browser press Enter
sleep 1
# ⚠️ IMPORTANT: MUST select date FIRST, then click confirm
# Calculate date: today + 7 days
# Click date (e.g., if today is 4th, click 11th)
DATE_REF=$(agent-browser snapshot -i | grep 'button "11"' | grep -o '@e[0-9]*')
agent-browser click $DATE_REF
sleep 1
# Verify button shows future date (e.g., "Send on Mar 11"), then click
CONFIRM_REF=$(agent-browser snapshot -i | grep 'Send on' | grep -o '@e[0-9]*' | head -1)
agent-browser click $CONFIRM_REF
```

**Why this is faster:**
- ✅ Uses `_scheduled` URL → Press Enter directly triggers time picker
- ✅ No need to right-click send button
- ✅ Minimal wait times (2s + 1s only)
- ✅ Direct element access

## First-Time Setup

**IMPORTANT**: First time using this skill, you need to log in once:

1. Run with `--headed` flag to see browser window
2. Scan QR code with your phone Telegram
3. Session will be saved automatically for future use

After first login, all future uses will be automatic.

## Default Target

**Default channel**: Scheduled messages in channel
- URL: `https://web.telegram.org/a/#-1001846396758_scheduled`
- This publishes to the scheduled messages queue
- Messages can be reviewed before publishing
- **Default schedule**: 7 days from today (选择当前日期 +7 天)

To change target, replace the chat ID in the URL.

## Hard Rules (Must Follow)

1. **Never use global paste hotkeys via AppleScript**:
   - Do NOT run `osascript ... keystroke "v" using command down` for image upload.
   - This can paste into unrelated apps (notes, terminal, editor) if browser is not frontmost.
2. **Only paste through browser automation**:
   - Click Telegram composer first, then run `agent-browser press Meta+v`.
   - This keeps input scoped to Telegram Web.
3. **Always operate in the correct target before sending**:
   - Ensure URL is `https://web.telegram.org/a/#-1001846396758_scheduled`.
   - If not in scheduled queue, click `Open scheduled messages` and re-check URL.
4. **Always validate after send/edit**:
   - Confirm message has expected blank lines.
   - Confirm media is real image content (not only link preview thumbnail).
   - Confirm no duplicate drafts remain.
5. **Use message-level menu for edits, not header menu**:
   - `More actions` in channel header opens channel settings/actions.
   - For scheduled draft edits, open message context menu (`right-click` draft) and click `Edit`.
6. **Avoid long chained commands during interactive steps**:
   - Do not combine many `agent-browser click ... && ...` actions in one command.
   - Run step-by-step to avoid stuck processes and mis-click side effects.

## Instructions

### Step 0: Prepare content with proper link format

**IMPORTANT**: Convert hyperlinks to Telegram Markdown format.

**Supported link formats**:
1. **Markdown links** (recommended): `[文本](URL)`
   - Example: `[All in Typeless](https://t.me/isaiahsystem/1388)`

2. **Plain URLs**: `https://example.com`
   - Will be auto-linked by Telegram

**Convert HTML links**:
- From: `<a href="URL">文本</a>`
- To: `[文本](URL)`

**Example conversion**:
```
Input:
查看 <a href="https://example.com">这篇文章</a>

Output:
查看 [这篇文章](https://example.com)
```

### Step 1: Check for saved session

Check if session file exists:
```bash
ls ~/.claude/telegram-session.json
```

- If exists: Load session with `--state` flag
- If not exists: Use `--headed` flag for first-time login

### Step 2: Open Telegram Web

**Default target** (scheduled messages):
```bash
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled
```

**Custom target**:
```bash
agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#[CHAT_ID]
```

**First time** (need login):
```bash
agent-browser --headed open https://web.telegram.org/a/#-1001846396758_scheduled
```

Wait for user to scan QR code if login is required.

### Step 2.1: Resolve target channel reliably (Required for custom targets)

Telegram Web may drop hash and land on `/a/`. Always re-resolve target with verification.

```bash
# 1) Try direct scheduled URL first
TARGET_ID="-1001407174982"  # replace
agent-browser open "https://web.telegram.org/a/#${TARGET_ID}_scheduled"
sleep 1
agent-browser get url

# 2) If URL is still /a/ (hash dropped), recover with search
# Search by channel name (preferred) or known ID/name keyword
agent-browser snapshot -i | grep 'textbox "Search"'
agent-browser click @eXX
agent-browser fill @eXX "404 KIDS SEE GHOSTS"   # replace with real channel name
sleep 1

# 3) Click channel card entry (not message preview)
agent-browser snapshot -i
agent-browser click @eYY
sleep 1

# 4) Open scheduled queue from channel composer area
agent-browser snapshot -i | grep 'Open scheduled messages'
agent-browser click @eZZ
sleep 1
agent-browser get url
```

Required pass condition:
- URL must contain `#<TARGET_ID>_scheduled` before any send/edit operation.

### Step 3: Send message with proper formatting

**METHOD 1: Fast Scheduled Publishing** (⚡ Recommended for scheduled messages)

Use this method when publishing to `_scheduled` channel:

```bash
# 1. Wait minimal time (2s)
sleep 2

# 2. Input content
REF=$(agent-browser snapshot -i | grep 'textbox "Broadcast"' | grep -o '@e[0-9]*')
agent-browser click $REF
agent-browser eval "(function() {
const msg = \`<b>Title</b>\\n\\nContent...\\n\\n<a href=\\\"URL\\\">Link</a>\`;
const box = document.querySelector('[contenteditable=\\\"true\\\"]');
if (box) {
    box.innerHTML = msg.replace(/\\\\n/g, '<br>');
    box.dispatchEvent(new Event('input', { bubbles: true }));
}
})()"

# 3. Press Enter to trigger time picker
agent-browser press Enter
sleep 1

# 4. Select date and confirm
DATE_REF=$(agent-browser snapshot -i | grep 'button "19"' | grep -o '@e[0-9]*')
agent-browser click $DATE_REF
CONFIRM_REF=$(agent-browser snapshot -i | grep 'Send.*at' | grep -o '@e[0-9]*' | head -1)
agent-browser click $CONFIRM_REF
```

**Total time: ~4 seconds** (2s wait + 1s + 1s)

**METHOD 2: Right-click Send Button** (For regular channels)

Use this when NOT using `_scheduled` URL:

```bash
# 1. Wait for page to load
sleep 2

# 2. Get message input box reference
agent-browser snapshot -i | grep "textbox \"Message\""
# Output: textbox "Message" [ref=eXX]

# 3. Click the message box
agent-browser click @eXX

# 4. Use JavaScript to set content (preserves line breaks)
agent-browser eval "(function() {
const message = \`[YOUR_MESSAGE_CONTENT]\`;
const messageBox = document.querySelector('[contenteditable=\"true\"]');
if (messageBox) {
    messageBox.innerHTML = message.replace(/\\n/g, '<br>');
    messageBox.dispatchEvent(new Event('input', { bubbles: true }));
    return 'Success';
}
return 'Failed';
})()"

# 5. Right-click send button for schedule option
agent-browser mouse move 1080 676
agent-browser mouse down right
agent-browser mouse up right
sleep 1

# 6. Click "Schedule Message"
SCHEDULE_REF=$(agent-browser snapshot -i | grep 'Schedule Message' | grep -o '@e[0-9]*')
agent-browser click $SCHEDULE_REF

# 7. Select date and confirm
# (same as Method 1 steps 4)
```

**Total time: ~5-6 seconds**

**Why JavaScript?**
- Direct typing with `agent-browser type` loses line breaks
- Telegram Web uses `contenteditable` div, not textarea
- Setting `innerHTML` with `<br>` tags preserves formatting

**METHOD 3: Image + Caption Publishing** (Use for posts with images)

Use this method when user provides an image path and message text:

```bash
# 1. Click composer to avoid stale focus
REF=$(agent-browser snapshot -i | grep 'textbox "Broadcast"' | grep -o '@e[0-9]*')
agent-browser click $REF

# 2. Put image into clipboard (binary only, no keypress here)
IMG="/absolute/path/to/image.png"
osascript -e 'set the clipboard to (read (POSIX file "'"$IMG"'") as «class PNGf»)'

# 3. Paste image INSIDE Telegram only
agent-browser press Meta+v

# 4. Verify attachment editor appears
agent-browser snapshot -i | grep -E 'Cancel attachments|Add a caption|Next'

# 5. Fill caption with explicit blank lines
CAPTION_REF=$(agent-browser snapshot -i | grep 'textbox "Add a caption...' | grep -o '@e[0-9]*')
agent-browser fill $CAPTION_REF "Title
https://example.com

Paragraph 1...

Paragraph 2...

#tools"

# 6. Click Next and schedule
NEXT_REF=$(agent-browser snapshot -i | grep 'button "Next"' | grep -o '@e[0-9]*')
agent-browser click $NEXT_REF
DATE_REF=$(agent-browser snapshot -i | grep 'button "11"' | grep -o '@e[0-9]*')
agent-browser click $DATE_REF
CONFIRM_REF=$(agent-browser snapshot -i | grep 'Send on' | grep -o '@e[0-9]*' | head -1)
agent-browser click $CONFIRM_REF
```

Notes:
- `agent-browser fill` can visually collapse spacing in some views; canonical check is post-send DOM verification.
- If editing an existing scheduled message with image, prefer message context menu `Edit` and update caption text first.
- Use `Replace an attachment` only when image itself must be changed.

### Step 3.1: Post-send Validation (Required)

After send/edit, run validation in scheduled queue:

```bash
# 1) Ensure scheduled queue URL
agent-browser get url

# 2) Find target messages by keyword (e.g., URL/domain)
agent-browser eval "(() => {
  const msgs=[...document.querySelectorAll('[id^=\"message-\"]')]
    .filter(m => m.id !== 'message-input-text')
    .filter(m => (m.innerText||'').includes('appstoreprice.org'));
  return msgs.map(m => ({
    id:m.id,
    time:(m.querySelector('.message-time')?.textContent||'').trim(),
    // Validate real image media, not only tiny preview icon
    hasBigImage:[...m.querySelectorAll('img,.media-inner,.full-media')]
      .some(el => el.getBoundingClientRect().width > 120 || el.getBoundingClientRect().height > 120),
    // Validate blank lines were preserved
    hasDoubleBreak:(m.innerText||'').includes('\\n\\n')
  }));
})()"
```

Required pass conditions:
- Exactly one target draft remains.
- `hasBigImage = true`
- `hasDoubleBreak = true`
- Final title has no debug prefix (e.g. remove `【带图版】` before finalizing).

### Step 3.2: Safe Edit Flow for Existing Scheduled Draft (Image Caption)

When draft exists but formatting is wrong, edit in-place instead of re-uploading:

```bash
# 1) Find target draft (exclude input area)
agent-browser eval "(() => {
  const m=[...document.querySelectorAll('[id^=\"message-\"]')]
    .filter(x => x.id !== 'message-input-text')
    .find(x => (x.innerText||'').includes('appstoreprice.org'));
  return m?.id || null;
})()"

# 2) Open message context menu (not header More actions)
# If ref click is unstable, use DOM contextmenu:
agent-browser eval "(() => {
  const m=[...document.querySelectorAll('[id^=\"message-\"]')]
    .filter(x => x.id !== 'message-input-text')
    .find(x => (x.innerText||'').includes('appstoreprice.org'));
  if (!m) return {ok:false};
  const r=m.getBoundingClientRect();
  m.dispatchEvent(new MouseEvent('contextmenu',{
    bubbles:true,cancelable:true,button:2,clientX:r.left+20,clientY:r.top+20
  }));
  return {ok:true,id:m.id};
})()"

# 3) Click Edit and rewrite caption via innerHTML to preserve blank lines
agent-browser click @eEDIT
agent-browser eval "(() => {
  const msg = `Title\nhttps://example.com\n\nParagraph 1...\n\nParagraph 2...\n\n#tools`;
  const box=[...document.querySelectorAll('[contenteditable=\"true\"][aria-label=\"Broadcast\"]')]
    .find(el => el.getBoundingClientRect().width > 100);
  if (!box) return {ok:false};
  box.innerHTML = msg.replace(/\n/g,'<br>');
  box.dispatchEvent(new Event('input',{bubbles:true}));
  return {ok:true};
})()"
agent-browser click @eSAVE
```

Use `Replace an attachment` only when image itself must be replaced.

### Step 3.3: Duplicate Cleanup (Required when retries happened)

If multiple drafts exist for same URL/content:
1. Keep newest or explicitly requested one.
2. Delete all other duplicates via context menu `Delete`.
3. Re-run Step 3.1 validation until only one target draft remains.

### Step 4: Save session (first time only)

After successful login and message send:
```bash
agent-browser state save ~/.claude/telegram-session.json
```

### Step 5: Close browser

```bash
agent-browser close
```

## Complete Workflow Example

```bash
# Check if session exists
if [ -f ~/.claude/telegram-session.json ]; then
    # Use saved session
    agent-browser --headed --state ~/.claude/telegram-session.json open https://web.telegram.org/a/#-1001846396758_scheduled
else
    # First time - need login
    agent-browser --headed open https://web.telegram.org/a/#-1001846396758_scheduled
    # Wait for user to scan QR code
    echo "Please scan QR code with your phone"
    read -p "Press Enter after logging in..."
fi

# Wait for page load
sleep 2

# Get message box reference
REF=$(agent-browser snapshot -i | grep 'textbox "Message"' | grep -o '@e[0-9]*')

# Click message box
agent-browser click $REF

# Set message content with JavaScript (with proper link formatting)
agent-browser eval "(function() {
const message = \`**插槽系统**

把现在所有新东西和工具都当做插槽插件，最重要的是打造你的 Core Slot 系统，其它只是镶嵌物，随时更删。

比如我的语音插槽迭代：讯飞语音到豆包浏览器语音、到 VoiceNotes 到 Voice Ink 到 Spokenly 到现在的 Typeless，核心系统就是输入层迭代。

**相关链接：**
1. [All in Typeless](https://t.me/isaiahsystem/1388)
2. [两种写作](https://t.me/isaiahsystem/1385)
3. [Dia](https://t.me/isaiahsystem/1440)\`;
const messageBox = document.querySelector('[contenteditable=\"true\"]');
if (messageBox) {
    messageBox.innerHTML = message.replace(/\\n/g, '<br>');
    messageBox.dispatchEvent(new Event('input', { bubbles: true }));
    return 'Success';
}
return 'Failed';
})()"

# Send message
agent-browser press Enter

# Save session if first time
if [ ! -f ~/.claude/telegram-session.json ]; then
    agent-browser state save ~/.claude/telegram-session.json
fi

# Close browser
agent-browser close
```

## Configuration

### Default target

**Channel**: `-1001846396758_scheduled` (scheduled messages queue)
- URL: `https://web.telegram.org/a/#-1001846396758_scheduled`
- Messages go to scheduled queue for review before publishing
- Can set publish time or publish immediately

### Custom targets

To publish to different chats:

1. Open Telegram Web
2. Navigate to your target chat
3. Copy the chat ID from URL: `https://web.telegram.org/a/#[CHAT_ID]`
4. Use that ID in the open command

**Common URL patterns**:
- Regular chat: `#123456789`
- Channel scheduled: `#-1001234567890_scheduled`
- Specific message thread: `#123456789_789`

### Link formatting

**Always use Markdown format for links**:
```
[Link Text](https://example.com)
```

**Examples**:
- `[All in Typeless](https://t.me/isaiahsystem/1388)`
- `[GitHub](https://github.com/user/repo)`
- `[文章标题](https://example.com/article)`

**Do NOT use**:
- HTML: `<a href="URL">text</a>` ❌
- Plain URLs without context (unless intentional)

### Session file location

Session is saved to: `~/.claude/telegram-session.json`

This file contains:
- Cookies
- Local storage
- Session tokens

**Keep this file secure** - it allows access to your Telegram account.

## Troubleshooting

### Login required every time

**Problem**: Session not being saved or loaded

**Solution**:
```bash
# Check if session file exists
ls -la ~/.claude/telegram-session.json

# If exists, make sure to use --state flag
agent-browser --state ~/.claude/telegram-session.json open ...
```

### Line breaks not preserved

**Problem**: Message appears as one long line

**Solution**: Use JavaScript method (Step 3) instead of `agent-browser type`

### Links not clickable

**Problem**: Links appear as plain text

**Solution**: Use Markdown format `[text](URL)` instead of HTML or plain URLs

### Wrong app received paste content

**Problem**: Image/text was pasted into notes/editor/terminal instead of Telegram.

**Root cause**: Global AppleScript keystroke paste used while non-browser app was frontmost.

**Solution**:
```bash
# Never use AppleScript keystroke paste for Telegram posting
# Use only:
agent-browser click @eXX   # Broadcast textbox
agent-browser press Meta+v
```

Then confirm attachment editor appears:
```bash
agent-browser snapshot -i | grep -E 'Cancel attachments|Add a caption|Next'
```

### Image appears missing after scheduling

**Problem**: Draft seems text-only even after upload.

**Solution**:
1. Run Step 3.1 validation and check `hasBigImage`.
2. If `hasBigImage=false`, recreate the draft using Method 3.
3. Delete text-only duplicates (Step 3.3).

### Open URL lands on `/a/` instead of target hash

**Problem**: `agent-browser open https://web.telegram.org/a/#<id>_scheduled` shows `https://web.telegram.org/a/`.

**Root cause**: Telegram Web restores previous state and ignores hash on some sessions.

**Solution**:
1. Use Step 2.1 recovery flow.
2. Search + click channel card, then click `Open scheduled messages`.
3. Verify URL contains `#<id>_scheduled` before continuing.

### `agent-browser click` gets stuck

**Problem**: click command hangs on dynamic elements (menus/overlays).

**Solution**:
```bash
# 1) Stop stuck click process
ps aux | rg 'agent-browser click'
kill <PID>

# 2) Retry with smaller single steps (no long && chain)
agent-browser snapshot -i
agent-browser click @eXX
sleep 1
agent-browser snapshot -i
```

### Wrong `More actions` menu opened

**Problem**: Clicking `More actions` opens channel settings instead of draft actions.

**Root cause**: Header `More actions` was clicked, not message context menu.

**Solution**:
1. Right-click target message bubble.
2. Use context menu entries: `Edit`, `Delete`, `Reschedule`.
3. Never use header menu for draft edit/delete.

### Message box not found

**Problem**: `textbox "Message"` not in snapshot

**Solution**:
```bash
# Wait longer for page to load
sleep 5

# Check full snapshot
agent-browser snapshot -i

# Look for contenteditable element
agent-browser eval "document.querySelector('[contenteditable=\"true\"]')"
```

### QR code expired

**Problem**: QR code shows "expired" message

**Solution**:
```bash
# Reload page
agent-browser reload

# Wait for new QR code
sleep 2
```

## Best Practices

1. **Always use --headed flag**: Helps debug issues and see what's happening
2. **Save session after first login**: Avoids repeated logins
3. **Use JavaScript for content**: Preserves formatting correctly
4. **Wait for page load**: Add `sleep 2` after opening page
5. **Check snapshot first**: Verify elements exist before interacting
6. **Validate with DOM, not list preview**: Chat list may collapse line breaks; validate in message DOM
7. **Do not leave debug prefixes**: Remove markers like `【带图版】` before final submission
8. **Treat retries as transactional**: If retry happened, always dedupe before finishing

## Security Notes

- Session file contains authentication tokens
- Keep `~/.claude/telegram-session.json` secure
- Don't share session file with others
- Session expires after ~1 year of inactivity
- Can revoke session from Telegram app: Settings > Devices

## Related Skills

- `agent-browser`: Core browser automation skill
- `social-post`: For posting to other social platforms
- `baoyu-post-to-x`: For posting to X/Twitter

---

**Created**: 2026-02-09
**Updated**: 2026-03-04
**Version**: 2.3.0
**Author**: Claude Code Skill Writer

**Changelog**:
- v2.3.0: Added robust custom-target navigation (`/a/` hash-drop recovery), safe message-level edit flow, validation filter to exclude `message-input-text`, anti-hang single-step execution guidance, and troubleshooting for wrong menu selection
- v2.2.0: Added hard safety rules, image+caption workflow, mandatory post-send validation, duplicate cleanup flow, and paste-misfire troubleshooting
- v2.1.0: Updated default target to scheduled messages, added link formatting guide
- v2.0.0: Added session management and JavaScript-based formatting
- v1.0.0: Initial release
