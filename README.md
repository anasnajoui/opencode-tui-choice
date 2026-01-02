# OpenCode TUI Vertical Permission Selector

This patch changes OpenCode's permission prompt from horizontal left/right navigation to vertical up/down navigation, similar to Claude Code's checkbox-style interface.

## Before (Original)
```
Allow Edit? [Allow once] [Allow always] [Reject]
            ◄────────────────────────────────►
                     h/l to navigate
```

## After (This Patch)
```
△ Permission required
→ Edit src/app.ts

● Allow once
  Allow always
  Reject

↑↓ select    enter confirm
```

## Changes Made

1. **Navigation**: `left/right` (h/l) → `up/down` (j/k)
2. **Layout**: Horizontal row → Vertical column
3. **Selection indicator**: Added `●` for selected option
4. **Help text**: Updated to show `↑↓` instead of `⇆`

## Installation

### Option 1: Apply the patch

```bash
# Clone OpenCode
git clone https://github.com/sst/opencode.git
cd opencode

# Apply the patch
git apply /path/to/vertical-permission-ui.patch

# Build
bun install
bun run build
```

### Option 2: Replace the file

Copy `permission.tsx` to:
```
packages/opencode/src/cli/cmd/tui/routes/session/permission.tsx
```

Then build:
```bash
bun install
bun run build
```

## File Modified

- `packages/opencode/src/cli/cmd/tui/routes/session/permission.tsx`

## Contributing to OpenCode

If you want this upstream, consider opening a PR at [sst/opencode](https://github.com/sst/opencode).
