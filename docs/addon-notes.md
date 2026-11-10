# CastQueueOverlay: reference notes

Moved out of `CLAUDE.md` so a session does not load them every time. Nothing here is a rule
that applies to other addons: those live in the `wow-addon` skill's `writing-rules.md`.

## Key Features

- Visualizes the SpellQueueWindow (latency compensation window) on your cast bar
- Automatically attaches to the default player cast bar (PlayerCastingBarFrame)
- Supports attaching to custom cast bars via frame name
- Configurable color and opacity via the options window (`/cqo`)
- Automatically adjusts when cast bar is resized (via Edit Mode)
- Updates when SpellQueueWindow CVar changes
- Hides when not casting/channelling
- Handles Evoker empowered casts, including the hold-at-max-stage tail of the bar

## Key Functions

### Core Logic (CastQueueOverlay.lua)
- `ResolveCastBar()` - Determines which frame to attach overlay to
- `EnsureOverlay()` - Creates/updates the overlay texture
- `ApplyOverlay(startMS, endMS)` - Core logic that calculates and positions overlay
- `addon.Refresh()` - Public method to refresh overlay (called on CVAR_UPDATE, bar resize, etc.)
- `addon.SetCastBarByName(name)` - Public method to change which frame the overlay attaches to
- `addon.GetCastBarName()` - Returns currently configured frame name

### Event Handling
- `PLAYER_LOGIN` - Initial overlay creation
- `CVAR_UPDATE` - Refresh when SpellQueueWindow changes (filtered on arg1; see decision #9)
- Unit spellcast events (UNIT_SPELLCAST_START, _DELAYED, _CHANNEL_START, _CHANNEL_UPDATE, _EMPOWER_START, _EMPOWER_UPDATE, _STOP, _FAILED, _INTERRUPTED, _CHANNEL_STOP, _EMPOWER_STOP) - Show/hide/update overlay based on cast state

### Options Panel (CastQueueOverlayOptions.lua)
- A tab per overlay, each with an enable toggle, a colour swatch, and either the value it
  currently resolves to or (for `custom`) an editable millisecond field
- Colour picker with alpha support, in its own window
- Channelling section: a toggle plus an inline opacity slider that is **disabled and explains
  itself** while the toggle is off (it was a separate popup window until 2026-08-25; the row
  form removed a frame, a heading and a teardown path)
- Manual frame name input, Apply, and the click-to-select frame picker
- Syncs with slash command and core addon
- Built lazily on the first `/cqo`, on the cursor in `CastQueueOverlayLayout.lua`. The window
  and the colour picker both remember where they were dragged, in `CastQueueOverlayDB.windows`.

### Slash Command (`/cqo`)
- `/cqo` - Opens the options panel. No arguments; see decision #4.

## Implementation Details

- Overlay is a texture attached to the cast bar with OVERLAY strata
- Width is calculated as: `(SpellQueueWindow / castDuration) * barWidth`
- Positioned to the RIGHT side of the cast bar (trailing portion)
- Automatically hides when not casting/channelling or when SpellQueueWindow is 0
- Uses `CastQueueOverlayDB` saved variables table for persistence
- Uses WoW's CreateFrame API and standard XML/UI conventions

## Extension Points

- `addon.OnColorChangedExternally()` - Called when color changes via slash command
- `addon.OnCastBarChanged(name)` - Called when cast bar frame is changed
- These allow the options panel to stay synchronized with core addon state

## Secret values, as they apply here

**The player is explicitly exempt.** `SecretPredicatesDocumentation.lua`:
`SecretWhenUnitSpellCastRestricted` - "Guarded APIs and events produce secret values **if the
unit being queried for cast information is not the player or their pet.**" So
`UnitCastingInfo("player")` / `UnitChannelInfo("player")` return real numbers under every
restriction gate; `endMS - startMS`, the `castDuration <= 0` branch, and `overlay:SetWidth(...)`
are safe as written.

- **The exemption is `player`-only for this addon.** Pointing it at a target/focus/nameplate cast
  bar makes `startTimeMs`/`endTimeMs` secret and `SetWidth` is simply rejected
  (`SecretArguments = "AllowedWhenUntainted"`, and addon code is tainted). Any such feature
  needs a different design, not a patch.
- `startTimeMs`/`endTimeMs` carry no `NeverSecret` flag, unlike `isTradeskill`, `castBarID` and
  `delayTimeMs`. Check the predicate's documentation, not just the field flags.
- Still worth doing once: `/console addonCombatRestrictionsForced 1`, cast, confirm, set back
  to `0`.

**Secrets DO reach this addon from other addons' frames.** The frame picker walks arbitrary
regions and measures them; third-party bars size textures from secret data (confirmed:
`attempt to compare local 'w' (a secret number value, ...)` from an anonymous `Texture` owned by
`EllesmereUIResourceBars.lua:1711`). The helper treats "the check itself failed" as secret:
declining to rank a region is always safe. `issecretvalue(v)` is the screening tool
(`FrameScriptDocumentation.lua`; Blizzard uses it at `Blizzard_ScriptErrorsFrame.lua:105` and
`Pools.lua:274`). The general rule (truthiness is safe, ordered comparison throws, arithmetic
propagates, screen values read off frames you do not own) is in the skill's `writing-rules.md`.

## Open question: not yet verified in game

`C_Spell.GetSpellQueueWindow()` exists at 12.1.0 and returns a **number** with no secret flags -
arguably a better source than `tonumber(GetCVar("SpellQueueWindow"))`. Deliberately *not*
adopted: the docs state no unit for its return, and the addon's premise is the CVar's documented
milliseconds. Compare the two in game before switching; if they agree, the C_Spell call is the
cleaner source.

## Docs in this folder

`api-*.md` are WoW API snapshots that predate the vendored reference and are **not**
authoritative; `api-colorpicker.md` in particular describes `cancelFunc` incorrectly. Prefer the
`wow-addon` skill.
