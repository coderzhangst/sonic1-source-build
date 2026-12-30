# Building Sonic the Hedgehog 1 (Japanese Version) from Source — A Tutorial

Goal: build a working 512KB SEGA Mega Drive ROM from the source tree. All five artifacts (AC / TBL / ACTTBL / DATA / HEGBNK) come from source, and the result is byte-for-byte identical to Sega's original 1991 ROM.

Environment: Ubuntu-based Linux.

## 0. How the Build Works

Building a normal program is compile → assemble → link: the compiler turns a high-level language into assembly code, the assembler turns assembly into machine-code object files, and the linker joins multiple object files into an executable.

This game is written **entirely in assembly**, so there is no "compile" step — only the last two:

1. **Assembling (with the x68k tool, included in the zip)**: translates `.ASM` / `.S` source files into `.OBJ` object files — each instruction becomes machine code, addresses within a module are fixed, while references between modules remain unresolved symbols;
2. **Linking (with the l68 tool, included in the zip)**: following the object list and order in a `.LNK` control file, joins multiple `.OBJ` files into a single `.S28` with absolute addresses (Motorola S-Record format, directly loadable by flash programmers/emulators).

The whole ROM is tiled from five **independently assembled+linked** components (code/data blocks at fixed addresses): AC (main program), DATA (tiles/level data), TBL (code relocated into RAM at runtime), ACTTBL (action script tables), and HEGBNK (Z80 sound driver). Each is laid directly into its own address range within the 512KB space, and the remaining unfilled areas are padded with 0xFF — no overlaying, no compression, like laying ceramic tiles.

## 1. Install Dependencies

```bash
sudo apt update
sudo apt install -y dosbox-x srecord mednafen libarchive-zip-perl
```

## 2. Create the Directory, Place the Archive, and Unpack

```bash
mkdir ~/sonic_proj
```

Download `Sonic Source Code.zip` (no download link is provided here for copyright reasons), move it into `~/sonic_proj`, and unpack:

```bash
mv "/path/to/download/Sonic Source Code.zip" ~/sonic_proj/
cd ~/sonic_proj
unzip "Sonic Source Code.zip"
```

Move the 1991 original artifacts aside for comparison (the build regenerates these files; the source tree should not keep ready-made artifacts):

```bash
mkdir ref1991
mv SONIC1/JPN/AC.S28 \
   SONIC1/JPN/TBL.S28 \
   SONIC1/JPN/ACTTBL.S28 \
   SONIC1/JPN/DATA/DATA.S28 \
   SONIC1/SND/HEGBNK.S28 \
   SONIC1/SND/HEGVDT.S28 \
   ref1991/
ls ref1991/
```

## 3. Prepare Control Files and Batch Scripts (run in a Linux terminal)

DOSBox cannot see files newly created in a mounted directory after it starts, so everything must be created before launch. All Linux commands below assume the current directory is ~/sonic_proj (you cd'ed there in step 2).

l68 needs a .LNK control file, otherwise it enters interactive mode and reports Not Enough Memory. Create them in the text format DOS requires: all three files use CRLF line endings and end with 0x1A:

```bash
printf 'tbl\r\n0\r\n\r\ntbl\r\n_\r\ns\r\n\x1a' > SONIC1/JPN/TBL.LNK
printf 'acttbl\r\n0\r\n\r\nacttbl\r\n_\r\ns\r\n\x1a' > SONIC1/JPN/ACTTBL.LNK
printf 'HEGVDT\r\n0\r\n\r\nHEGVDT\r\n_\r\ns\r\n\x1a' > SONIC1/SND/HEGVDT.LNK
```

Compilation batch scripts (linking always lives in separate scripts; every script ends with l68):

```bash
printf '%s\r\n' 'C:' 'call al all' > SONIC1/JPN/MAIN.BAT
printf '%s\r\n' 'C:' 'x68k -q tbl' 'x68k -q acttbl' > SONIC1/JPN/TBLACT.BAT
printf '%s\r\n' 'C:' 'l68 tbl' > SONIC1/JPN/TBLINK.BAT
printf '%s\r\n' 'C:' 'cd data' 'l68 data' > SONIC1/JPN/DATALINK.BAT
printf '%s\r\n' 'C:' 'l68 acttbl' > SONIC1/JPN/ACTLINK.BAT
printf '%s\r\n' 's:' 'l68 HEGVDT' > SONIC1/SND/VDLINK.BAT
```

Create BNK.BAT separately (30 sound-driver source files, one per line):

```bash
printf '%s\r\n' \
  's:' \
  'x68k -q HEGCNT' \
  'x68k -q HEGPSG' \
  'x68k -q HEGCMD' \
  'x68k -q HEGSETB' \
  'x68k -q HEGTB' \
  'x68k -q HEGPCM' \
  'x68k -q HEGSNG81.S' \
  'x68k -q HEGSNG82.S' \
  'x68k -q HEGSNG83.S' \
  'x68k -q HEGSNG84.S' \
  'x68k -q HEGSNG85.S' \
  'x68k -q HEGSNG86.S' \
  'x68k -q HEGSNG87.S' \
  'x68k -q HEGSNG88.S' \
  'x68k -q HEGSNG89.S' \
  'x68k -q HEGSNG8A.S' \
  'x68k -q HEGSNG8B.S' \
  'x68k -q HEGSNG8C.S' \
  'x68k -q HEGSNG8D.S' \
  'x68k -q HEGSNG8E.S' \
  'x68k -q HEGSNG8F.S' \
  'x68k -q HEGSNG90.S' \
  'x68k -q HEGSNG91.S' \
  'x68k -q HEGSNG92.S' \
  'x68k -q HEGSNG93.S' \
  'x68k -q HEGSE1.S' \
  'x68k -q HEGSE2.S' \
  'x68k -q HEGSE3.S' \
  'x68k -q HEGBSE.S' \
  'x68k -q HEGVDT' \
  'l68 all' \
  > SONIC1/SND/BNK.BAT
```

Verify that all batch scripts were created:

```bash
ls -l SONIC1/JPN/MAIN.BAT SONIC1/JPN/TBLACT.BAT SONIC1/JPN/TBLINK.BAT \
        SONIC1/JPN/DATALINK.BAT SONIC1/JPN/ACTLINK.BAT SONIC1/SND/BNK.BAT SONIC1/SND/VDLINK.BAT
```

Notes: MAIN.BAT = assemble+link the whole main program (4.1, using the AL.BAT shipped with the source tree), TBLACT.BAT = assemble TBL/ACTTBL (4.2), TBLINK.BAT = link TBL (4.3), DATALINK.BAT = link DATA (4.4), ACTLINK.BAT = link ACTTBL (4.5), BNK.BAT = sound-driver assemble+link (4.6), VDLINK.BAT = link HEGVDT (4.7). Song/sound sources use the `.S` extension; everything else is `.asm`.

Beware (two pitfalls of DOS batch files, both avoided by the scripts above):

1. `al` is itself a batch file (AL.BAT). Invoking one batch file from another requires **call**; otherwise control transfers to it and never comes back;
2. When `l68` runs, it reads one extra line from the batch file that invoked it — the command immediately after it gets "swallowed" and never executes. So `l68` must always be the last line of a batch file, with nothing after it. Running `l68` manually at the DOS prompt has no such problem.

## 4. Launch DOS and Compile

Build order: finish all compilation and linking on the C: drive first (4.1–4.5), then switch to the s: drive for the sound driver (4.6–4.7).

```bash
mkdir -p SONIC1/JPN/OBJ && \
SDL_VIDEODRIVER=x11 SDL_RENDER_DRIVER=software LIBGL_DRI3_DISABLE=true PAN_MESA_DEBUG=noafbc \
  dosbox-x \
  -set "output=surface" \
  -set "cpu cycles=53000" \
  -c "mount c $PWD/SONIC1/JPN" \
  -c "mount h $PWD/SONIC1/JPN/OBJ" \
  -c "mount s $PWD/SONIC1/SND" \
  -c "mount v $PWD/SONIC3in1/MC68K" \
  -c 'PATH %PATH%;V:\\;s:\\' \
  -c "c:"
```

Notes: C: = SONIC1/JPN sources, H: = OBJ intermediate disk, s: = sound-driver sources, V: = SONIC3in1/MC68K toolchain (x68k/l68), already added to PATH. dosbox-x's mount parameter requires absolute paths, hence the $PWD concatenation (so you must cd to ~/sonic_proj first); all other Linux commands in this guide also assume ~/sonic_proj as the current directory. If the window is closed, just run the command above again.

### 4.1 Main Program (run on the C: drive)

At the DOS prompt inside the dosbox-x window, run:

```batch
main
```

Success: x68k assembles every file without errors (compilation takes a while), and the final link produces OBJ/AC.S28. `cf` / `erx68k` reporting Bad command is harmless — those ICE debug tools are missing; just ignore.

### 4.2 TBL / ACTTBL Assembly (run on the C: drive)

At the DOS prompt inside the dosbox-x window, run:

```batch
tblact
```

Success: `x68k -q` prints nothing on success; it produces TBL.OBJ and ACTTBL.OBJ. This step only assembles, no linking — having no S28 output is normal.

### 4.3 TBL Linking (run on the C: drive)

At the DOS prompt inside the dosbox-x window, run:

```batch
tblink
```

Success: `l68 tbl` reports Link Errors: 0, producing TBL.S28.

### 4.4 DATA Linking (run on the C: drive)

At the DOS prompt inside the dosbox-x window, run:

```batch
datalink
```

Success: `l68 data` reports Link Errors: 0, producing DATA.S28.

### 4.5 ACTTBL Linking (run on the C: drive)

After 4.4 the current directory is C:\DATA; go back to the root first, then run:

```batch
cd ..
actlink
```

Success: `l68 acttbl` reports Link Errors: 0, producing ACTTBL.S28.

### 4.6 Sound Driver HEGBNK (run on the s: drive)

The sound-driver sources are all on the s: drive; switch over and compile:

```batch
s:
bnk
```

`x68k -q` printing nothing means success; final sign: `l68 all` reports Link Errors: 0, producing HEGBNK.S28.

### 4.7 HEGVDT Linking (run on the s: drive)

After 4.6 you are already on the s: drive; just run:

```batch
vdlink
```

Success: `l68 HEGVDT` reports Link Errors: 0, producing HEGVDT.S28.

Compilation and linking are finished — close dosbox-x.

```batch
exit
```

### 4.8 Verify Artifact Timestamps (run in a Linux terminal)

```bash
ls -l SONIC1/JPN/OBJ/AC.S28 SONIC1/JPN/DATA/DATA.S28
ls -l SONIC1/JPN/TBL.S28 SONIC1/JPN/ACTTBL.S28
ls -l SONIC1/SND/HEGBNK.S28 SONIC1/SND/HEGVDT.S28
```

All timestamps should be from today. If a file shows a 1991 date, it is an original shipped in the source tree and was not regenerated this time — go back to the corresponding step and rebuild. Do not leave it in the tree and carry on.

## 5. Merge the Artifacts, Fill the Gaps, and Self-Check

First merge the two sound-driver S28s into the JPN-layout SOUND/HEGBNK.S28:

```bash
srec_cat SONIC1/SND/HEGBNK.S28 \
         SONIC1/SND/HEGVDT.S28 \
         -o SONIC1/JPN/SOUND/HEGBNK.S28 -mot -address-length=3
```

512KB ROM layout (vertical; addresses increase from top to bottom):

```javascript
0x000000 ◀┐
          │ AC main program (contains the ROM header)  123,506 B   ← main
0x01E271 ◀┘
          ↕ gap (filled with 0xFF)                        1,166 B
0x01E700 ◀┐
          │ DATA tiles/level data                       278,976 B   ← datalink
0x0628BF ◀┘
          ↕ gap (filled with 0xFF)                           64 B
0x062900 ◀┐
          │ TBL (relocated into RAM at runtime)          34,340 B   ← tblink
0x06AF23 ◀┘
          ↕ gap (filled with 0xFF)                          220 B
0x06B000 ◀┐
          │ ACTTBL action script tables                  25,428 B   ← actlink
0x071353 ◀┘
          ↕ gap (filled with 0xFF)                        1,596 B
0x071990 ◀┐
          │ HEGBNK sound driver main body                31,992 B   ← bnk (l68 all)
0x079687 ◀┘
0x079688 ◀┐
          │ HEGVDT sound driver voice table              27,000 B   ← bnk (l68 HEGVDT)
0x07FFFF ◀┘
```

Merge the five S28s according to the ROM layout:

```bash
srec_cat SONIC1/JPN/OBJ/AC.S28 \
         SONIC1/JPN/TBL.S28 \
         SONIC1/JPN/ACTTBL.S28 \
         SONIC1/JPN/DATA/DATA.S28 \
         SONIC1/JPN/SOUND/HEGBNK.S28 \
         -o /tmp/sonic_native.bin -binary
```

Gap filling: the gaps between the five components are blank EPROM state (0xFF) on a real cartridge, while srec_cat fills with 0x00 by default when merging. If you do not fill them with 0xFF, the computed hashes will not match the original Sega ROM.

Self-check: the game at 0x300 computes a 16-bit sum over the whole ROM (0x200~end) and compares it against the checksum word at offset 0x18E of the ROM header (the 256-byte metadata area at 0x100–0x1FF: console name, serial number, checksum, region code, etc., defined by dc.b directives in MAIN.ASM). If they are not equal, the emulator shows a red screen. The summed range covers the whole ROM, including the four gaps — if the gaps are filled with 0x00 instead of 0xFF, the self-check fails.

```bash
python3 - <<'PY'
b = bytearray(open('/tmp/sonic_native.bin','rb').read())
if len(b) < 0x80000:
    b += b'\xff' * (0x80000 - len(b))
for s,e in [(0x01E272,0x01E6FF),(0x0628C0,0x0628FF),(0x06AF24,0x06AFFF),(0x071354,0x07198F)]:
    b[s:e+1] = b'\xff' * (e-s+1)
end = int.from_bytes(b[0x1A4:0x1A8],'big')
if end % 2: end -= 1
s = 0
for a in range(0x200, end+2, 2):
    s = (s + ((b[a]<<8)|b[a+1])) & 0xFFFF
hdr = int.from_bytes(b[0x18E:0x190],'big')
assert s == hdr, "self-check failed: computed=0x%04X header=0x%04X" % (s, hdr)
open('sonic1.md','wb').write(b)
print("self-check passed (0x%04X) -> sonic1.md" % s)
PY
```

If the check fails, one of the earlier artifacts is wrong — go back and investigate; do not modify the stored sum in the ROM.

Verify the artifact timestamp (should be today):

```bash
ls -l sonic1.md
```

Byte-for-byte comparison against the 1991 originals (no output = identical):

```bash
cmp SONIC1/JPN/OBJ/AC.S28 ref1991/AC.S28
cmp SONIC1/JPN/TBL.S28 ref1991/TBL.S28
cmp SONIC1/JPN/ACTTBL.S28 ref1991/ACTTBL.S28
cmp SONIC1/JPN/DATA/DATA.S28 ref1991/DATA.S28
cmp SONIC1/SND/HEGBNK.S28 ref1991/HEGBNK.S28
cmp SONIC1/SND/HEGVDT.S28 ref1991/HEGVDT.S28
```

Final verification — compare against the checksums published by the No-Intro database (https://datomatic.no-intro.org/index.php?page=show_record&s=32&n=1230) for the retail cartridge dump of "Sonic The Hedgehog (Japan, Europe, Korea) (En) (Rev A)":

- Size: 524288 bytes (512KB)
- CRC32: `afe05eee`
- MD5: `09dadb5071eb35050067a32462e39c5f`
- SHA-1: `69e102855d4389c3fd1a8f3dc7d193f8eee5fe5b`
- SHA-256: `1b7f6635bd713f37f3c2f44f302b872c2e3c5f56e63637918dad4637146900fd`

```bash
cd ~/sonic_proj

sha256sum -c <<< "1b7f6635bd713f37f3c2f44f302b872c2e3c5f56e63637918dad4637146900fd  sonic1.md"
sha1sum -c <<< "69e102855d4389c3fd1a8f3dc7d193f8eee5fe5b  sonic1.md"
md5sum  -c <<< "09dadb5071eb35050067a32462e39c5f  sonic1.md"
[ "$(crc32 sonic1.md)" = "afe05eee" ] && echo "crc32 OK" || echo "crc32 Failed"
```

All four lines reporting OK proves the ROM is byte-for-byte identical to the retail cartridge; any "FAILED" means going back to check the build.

## 6. Testing the ROM

```bash
SDL_VIDEODRIVER=x11 SDL_RENDER_DRIVER=software LIBGL_ALWAYS_SOFTWARE=1 LIBGL_DRI3_DISABLE=1 PAN_MESA_DEBUG=noafbc \
  mednafen -force_module md -md.region domestic_ntsc sonic1.md
```

| Option | Meaning |
|---|---|
| `SDL_VIDEODRIVER=x11` | Force SDL2 to use the X11 display backend, avoiding a black screen when SDL would otherwise pick Wayland/KMSDRM on some Linux distributions |
| `SDL_RENDER_DRIVER=software` | SDL2's 2D rendering uses pure software rendering; on some Linux distributions using OpenGL here errors out |
| `LIBGL_ALWAYS_SOFTWARE=1` | Mesa's OpenGL is forced onto software rasterization (llvmpipe), bypassing the virtual GPU |
| `LIBGL_DRI3_DISABLE=1` | Disable Mesa's DRI3 buffer swapping, avoiding screen corruption under VNC |
| `PAN_MESA_DEBUG=noafbc` | Disable AFBC (ARM frame buffer compression) in the Mali GPU's Panfrost driver, preventing image corruption |

Expected: SEGA logo → title screen (with music) → the game plays normally. Esc to quit.

**Controls** (official defaults): D-pad = `W/A/S/D`; A = numpad `3`; B = numpad `2`; C = numpad `1`; Start = Enter.
Fast-forward = `` ` `` (backtick); F5/F7 = save/load state; F1 = help screen (lists all bindings); F11 = hard reset; Esc = quit.
Rebind: press `ALT+SHIFT+1` in-game to rebind key by key. Official documentation: https://mednafen.github.io/documentation/

**Testing on Windows**: download the blastem emulator (https://www.retrodev.com/blastem/blastem-win64-1.0.0.zip), extract it, open the emulator, load `sonic1.md`, and run.

## Disclaimer

This tutorial is for educational and research purposes only, demonstrating the build process of the 1991 SEGA Mega Drive game *Sonic the Hedgehog*.

- All source code and related assets are the property of SEGA and/or their respective owners. This repository contains **no** game source code, ROMs, or binaries, and provides no means to obtain them; users must acquire the source code on their own and bear all legal responsibilities.
- The author is not affiliated with, endorsed by, or sponsored by SEGA.
- ROMs or other artifacts built with this tutorial remain within SEGA's rights and are **not** covered by this repository's open-source license.
- The user assumes all responsibility for any direct or indirect consequences of using this tutorial.

If you are a rights holder and believe this content infringes your rights, please contact the author and it will be removed promptly.
