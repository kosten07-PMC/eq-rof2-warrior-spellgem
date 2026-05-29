# EverQuest RoF2 Client — Warrior Spell Gem Investigation

**Platform:** EQEmu private server, Rain of Fear 2 (RoF2) client  
**Goal:** Enable spell gems, mana bar, and spellcasting for Warrior class (class 1) without changing the class ID  
**Status:** Deep investigation complete, root cause identified, final patch value outstanding

---

## Summary

Warriors in the RoF2 client are hardcoded to skip spell bar initialization. Through extensive binary analysis and patching, we traced the entire failure chain and applied 14 patches to `eqgame.exe`. Spell gem objects are now created in memory successfully. They are not visible because the display callback assigned to warriors is a stub that does nothing.

---

## Environment

| Item | Value |
|------|-------|
| Client | EverQuest Rain of Fear 2 (RoF2) |
| Server | EQEmu with PEQ database |
| Image base (relocated) | 0x00A40000 |
| VA formula | `runtime_VA = file_offset + 0xA40000 + 0xC00` |
| Tools used | Claude Code, x32dbg, frida, Python ctypes |

---

## The Failure Chain

Warriors arrive at spell bar initialization with a null slot list. This cascades through the following path, each step failing and being patched:

```
[CastSpellWnd+0x4C] = null (no slot list for warriors)
    |
    v
0x50CDD0: calls 0x51A290 (slot lookup index 0) -> returns 0
    |
    v
0x519550: builds init struct with [struct+0x08] = 0
    |
    v  [Patch 8] NOP bail
0x519710: checks [ESI+0x08] -> finds 0 -> falls through
    |
    v  [Patch 9] NOP bind failure bail
0x519788: 0x51A1B0 bind call fails -> falls through
    |
    v  [Patch 10] NOP crashing call
0x51979C: CALL 0x519FD0 with invalid ptr -> skipped
    |
    v  [Patch 11] JNZ -> JMP
0x5199FB: slot count=0 gate -> forced through
    |
    v  [Patch 14] NOP zero-write
0x51990B: [ESI+0x48] zeroed -> NOPed, preserving gem count
    |
    v  [Patches 12+13] NOP both gates
0x519A70: CALL 0x518610 (spell bar setup)
0x519A7B: JZ gate -> NOPed
0x519A86: JLE gate -> NOPed
    |
    v
0x519A88: CALL 0x518810 (warrior spell gem setup)
    |
    v
0x518838: CALL 0x52CC60 (spell gem factory) -> gem objects created in memory
```

---

## All 14 Patches Applied

| # | File Offset | Before | After | Purpose |
|---|-------------|--------|-------|---------|
| 1 | 0x518707 | 74 2A | 90 90 | NOP caster-flag gate #1 in spell bar setup |
| 2 | 0x51870C | 74 25 | 90 90 | NOP warrior class check #1 in spell bar setup |
| 3 | 0x51875A | 74 22 | 90 90 | NOP caster-flag gate #2 in spell bar setup |
| 4 | 0x51875F | 74 1D | 90 90 | NOP warrior class check #2 in spell bar setup |
| 5 | 0x00B4F5 | 74 44 | 90 90 | NOP warrior skip over vtable spell gem timer init |
| 6 | 0x098F71 | 7E 10 | 90 90 | NOP warrior AA window skip |
| 7 | 0x5198C6 | 0F 85 AB 00 00 00 | 90 90 90 90 90 90 | NOP JNZ - warriors fall through to native path |
| 8 | 0x51973F | 75 1F | 90 90 | NOP null-check JNZ - force warriors into main init |
| 9 | 0x519788 | 74 43 | 90 90 | NOP JZ - skip [ESI+0x08] bind failure |
| 10 | 0x51979C | E8 2F 08 00 00 | 90 90 90 90 90 | NOP crashing CALL to 0x519FD0 |
| 11 | 0x5199FB | 75 73 | EB 73 | JNZ->JMP - force outer loop into spell bar block |
| 12 | 0x519A86 | 7E 09 | 90 90 | NOP JLE gate before CALL 0x518810 |
| 13 | 0x519A7B | 74 77 | 90 90 | NOP JZ gate after spell bar setup return |
| 14 | 0x51990B | C7 46 48 00 00 00 00 | 90 90 90 90 90 90 90 | NOP zero-write to gem count on warrior path |

### patch_eq.py

```python
import shutil, os
src    = r"C:\path\to\EQEmulator\Imperium RoF2\eqgame.exe"
backup = src + ".backup"
if not os.path.exists(backup):
    shutil.copy2(src, backup)
    print(f"  Backup created: {backup}")
patches = [
    (0x518707, bytes([0x74, 0x2A]), bytes([0x90, 0x90])),
    (0x51870C, bytes([0x74, 0x25]), bytes([0x90, 0x90])),
    (0x51875A, bytes([0x74, 0x22]), bytes([0x90, 0x90])),
    (0x51875F, bytes([0x74, 0x1D]), bytes([0x90, 0x90])),
    (0x00B4F5, bytes([0x74, 0x44]), bytes([0x90, 0x90])),
    (0x098F71, bytes([0x7E, 0x10]), bytes([0x90, 0x90])),
    (0x5198C6, bytes([0x0F, 0x85, 0xAB, 0x00, 0x00, 0x00]), bytes([0x90, 0x90, 0x90, 0x90, 0x90, 0x90])),
    (0x51973F, bytes([0x75, 0x1F]), bytes([0x90, 0x90])),
    (0x519788, bytes([0x74, 0x43]), bytes([0x90, 0x90])),
    (0x51979C, bytes([0xE8, 0x2F, 0x08, 0x00, 0x00]), bytes([0x90, 0x90, 0x90, 0x90, 0x90])),
    (0x5199FB, bytes([0x75, 0x73]), bytes([0xEB, 0x73])),
    (0x519A86, bytes([0x7E, 0x09]), bytes([0x90, 0x90])),
    (0x519A7B, bytes([0x74, 0x77]), bytes([0x90, 0x90])),
    (0x51990B, bytes([0xC7, 0x46, 0x48, 0x00, 0x00, 0x00, 0x00]), bytes([0x90, 0x90, 0x90, 0x90, 0x90, 0x90, 0x90])),
]
with open(src, 'r+b') as f:
    for offset, expected, replacement in patches:
        f.seek(offset)
        current = f.read(len(expected))
        if current == expected:
            f.seek(offset)
            f.write(replacement)
            print(f"  PATCHED: 0x{offset:X}  {expected.hex()} -> {replacement.hex()}")
        elif current == replacement:
            print(f"  SKIP:    0x{offset:X}  already patched")
        else:
            print(f"  ERROR:   0x{offset:X}  unexpected bytes: {current.hex()} (expected {expected.hex()})")
print("Done.")
```

---

## Root Cause — Final Blocker

Gem objects are created successfully in memory. They are not rendered because `[ESI+0x20]` on the CastSpellWnd object holds a fallback stub (`VA 0x00F59160`) instead of the real display callback.

**The stub:**
```asm
0x518560: MOV EAX, [ESP+4]
          RET
```
This returns 0 for every `CALL EBX` inside `0x518610`, causing all 5 `JZ` bail-outs to fire. The function exits without positioning or rendering any gems.

**Why warriors get the stub:**

The real display callback comes from `[SpellSlotData+0x14]` where `SpellSlotData = [[main_window+0xD8]+0x0C]`. For caster classes this sub-object is created during init and holds a valid function pointer. For warriors `[main_window+0xD8]+0x0C` is null, so the init function at `0x519550` falls through to a hardcoded fallback assignment:

```asm
0x51964E: C7 46 20 60 91 91 00   MOV [ESI+0x20], 0x00919160  ; stub
```

**Patch 15** (not yet applied) replaces this with the real callback VA:
```
File offset 0x51964E: C7 46 20 XX XX XX XX
```
The 4 `XX` bytes are the real callback VA in little-endian. This value is unknown — it exists only transiently during spell bar initialization for caster classes and could not be captured through static analysis, memory scanning, or runtime hooks.

---

## Outstanding Work

**Patch 15 — Get the real callback VA**

The cleanest remaining paths:

1. **x32dbg breakpoint** — Break at `VA 0x00F4DA13` during caster login with spells scribed, read `[EAX+0x0C]` then `[[EAX+0x0C]+0x14]`. Requires a stable caster character with spells already in their spellbook.

2. **Static analysis of SpellSlotData constructor** — The function that creates the sub-object at `[main_window+0xD8]+0x0C` for casters writes the callback at `+0x14`. Finding this constructor and reading what it hardcodes there would give the VA without any runtime work.

3. **Community knowledge** — Other EQEmu servers running multiclass warriors have solved this. Their source or patch sets likely contain the callback VA directly.

---

## Server-Side Work (EQEmu)

These changes require no client patches and work independently:

| Feature | Method |
|---------|--------|
| Warrior mana | `UPDATE base_data` to copy Wizard mana values for class 1 |
| Spell scribing | `eq.scribe_spells(65, 1)` in `global_player.lua` `event_connect` |
| AA access | `GrantAlternateAdvancementAbility` in quest script |
| Warder pet | Quest script once scribing confirmed working |
| All skills | SQL bulk insert to `skill_caps` + `export_client_files` |

**global_player.lua warrior block:**
```lua
-- Warrior multiclass setup (runs once per character)
if e.self:GetClass() == Class.WARRIOR then
        local qglobals = eq.get_qglobals(e.self)
        if qglobals.warrior_setup == nil then
                eq.scribe_spells(65, 1)
                eq.set_global("warrior_setup", "1", 5, "F")
                e.self:Message(MT.Yellow, "Warrior multiclass abilities granted!")
        end
end
```

**Warrior mana SQL:**
```sql
UPDATE base_data w
JOIN base_data wiz ON wiz.class = 13 AND wiz.level = w.level
SET w.mana = wiz.mana
WHERE w.class = 1;
```

---

## Confirmed Dead Ends

- Patching mid-function addresses with frida `Interceptor.attach` — access violations, instructions cannot be relocated
- Runtime memory scanning for SpellSlotData — object is ephemeral, freed after init completes
- `[main_window+0xD8]+0x0C` null check workarounds — sub-object must exist for callback to be valid
- Patch 7 as JMP instead of NOP — forces warriors to non-warrior path, breaks everything downstream
- Function `0x519FD0` — crashes with invalid pointer when called for warriors, patched out entirely (patch 10)
- frida hook on `0x519550` and `0x518610` — hooks never fire even with spells scribed, timing issue unclear

---

## Key Addresses Reference

| Item | VA (relocated, base 0xA40000) | File Offset |
|------|-------------------------------|-------------|
| Image base | 0x00A40000 | -- |
| Fallback stub | 0x00F59160 | 0x518560 |
| Patch 15 site (stub assignment) | 0x00F5A24E | 0x51964E |
| Spell bar setup fn | 0x00F59210 | 0x518610 |
| Warrior spell gem setup fn | 0x00F59410 | 0x518810 |
| Spell gem factory | -- | 0x52CC60 |
| Outer caller | -- | 0x50CDD0 |
| Init fn | -- | 0x519550 |
| Outer caller function entry | -- | 0x519710 |
| CastSpellWnd string | 0x00F455E4 | 0x5E3DE4 |
| Spell gem global array | 0x00FB46A0 | -- |
| Slot count fn | -- | 0x51A210 |
| Slot lookup fn | -- | 0x51A290 |
| AA window warrior skip | 0x499B6E | 0x98F6E |

---

## Notes

- The RoF2 client binary relocates — do not assume image base 0x400000. Confirm with `mod.base("eqgame.exe")` in x32dbg or frida before using any addresses.
- All file offsets above are stable regardless of relocation.
- Spell scribing on the server side is a prerequisite for the spell bar init chain to fire at all. Without spells scribed, `0x50CDD0` is never called and none of the client patches have any effect.
- This investigation was conducted entirely through static binary analysis and runtime memory reading using Claude Code (AI-assisted reverse engineering).
