# ti-tms9918

The Texas Instruments TMS9918A video display processor and its 9928A and 9929A
variants, as a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-ti-tms9918`](https://github.com/emu198x/ti-tms9918/tree/main/crates/emu198x-ti-tms9918) | [crates.io](https://crates.io/crates/emu198x-ti-tms9918) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The ColecoVision, Memotech MTX, MSX, Sega SG-1000,
Sord M5, Spectravideo and Tatung Einstein use it.

## What it models

The crate models the chip as the machine's CPU sees it, with 16 KB of VRAM
behind two ports:

- **Display modes:** Graphics I, Graphics II, Text and Multicolor.
- **Sprites:** 32 sprites, with the four-per-line limit, the fifth-sprite
  flag, the coincidence flag, 8x8 and 16x16 sizes and magnification.
- **Colour:** the 15-colour palette.
- **Interrupt:** the vertical-blank interrupt, through the status register.
- **CPU access:** a data-port access waits for the next memory cycle the scan
  engine leaves free. The chip has no wait output, so a program that writes
  too fast loses bytes.
- **State:** saving and loading.

The caller steps it one dot at a time. Each background pixel is drawn at the
dot it is scanned out, so a mid-line register write affects only the pixels
drawn after it. Sprites are evaluated once per line, at dot 0.

The crate covers three variants. `VdpRegion::Ntsc` is 262 lines and
`VdpRegion::Pal` is 313. The crate's documentation says that, from the
programmer's side, frame timing is the only difference between the TMS9918A,
TMS9928A and TMS9929A. I have not checked later revisions; an open issue
records them as unqualified on the SG-1000 (see below).

## Using it

```rust
use emu198x_ti_tms9918::{Tms9918, VdpRegion};

let mut vdp = Tms9918::new(VdpRegion::Ntsc);
vdp.write_control(0x40); // register 1 value: display on
vdp.write_control(0x81); // register 1 select
for _ in 0..342 {
    vdp.tick(); // one dot
}
let status = vdp.read_status();
let pixels = vdp.framebuffer();
```

The [API documentation](https://docs.rs/emu198x-ti-tms9918) is on docs.rs.

## How it is checked

Each row is a test file in
[`tests/`](https://github.com/emu198x/ti-tms9918/tree/main/crates/emu198x-ti-tms9918/tests),
or the unit tests in
[`src/lib.rs`](https://github.com/emu198x/ti-tms9918/blob/main/crates/emu198x-ti-tms9918/src/lib.rs).
The data manual is the TMS9918A/9928A/9929A data manual of November 1982.
openMSX is an implementation, not a measurement of hardware.

| Area | Checked against |
|---|---|
| CPU access windows | Data manual section 2.1.5 and Table 2-2 for the worst-case gaps; openMSX's measurement on a real MSX for the Graphics II threshold |
| Sprite coincidence flag | Data manual sections 2.3.2 and 2.4.5 |
| Palette | Data manual Table 2-3, TMS9928A/9929A columns, with Rec. 601 coefficients |
| Sprite sizes, magnification and quadrant layout | Data manual Table 2-5 and Figure 2-21 |
| Four sprites per line, fifth-sprite flag | Data manual sections 2.3.3 and 2.4.5 |
| Framebuffer size by region, and the rest of the unit tests | Unit tests; most name no outside source |

No test here compares the crate with a recording from a real chip.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Ati-tms9918),
where this chip's issues carry the `chip:ti-tms9918` label. This list was last
checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

These are places where I don't know that the crate is right.

- **Later revisions.** An open issue records that only the SG-1000's early
  TMS9918 is qualified, and that later TMS9118 and custom-VDP revisions are
  not.
  ([emu198x#2538](https://github.com/emu198x/emu198x/issues/2538))
- **The delay before a CPU access is served.** The manual gives
  "approximately 2 microseconds". The crate uses seven dots, as openMSX does.
  openMSX measured writes corrupting on a real MSX at a spacing the crate
  serves cleanly. It found eight or nine dots reproduced that, but eight
  corrupted a game, so it kept seven. The crate's boundary is one cycle out.
- **What happens when a program overruns the windows.** The manual does not
  say. The crate follows openMSX: the late request replaces the pending one,
  the earlier byte is lost, and the address advances once for the two.
- **Access windows in the horizontal border.** The windows come from
  openMSX's tables, which its authors pieced together from a timing diagram
  and the manual. In the horizontal border the sprite fetches leave a gap
  that the manual's table does not show. The crate follows the diagram, as
  openMSX does.
- **The PAL frame.** The manual tables only the 262-line frame. The PAL
  border sizes come from MAME's `315_5124.h`, split in the same ratio as the
  NTSC ones.
- **Status register bit positions.** The figure in the OCR of the manual is
  garbled. The positions F, 5S and C at bits 7, 6 and 5, with the sprite
  number in bits 4 to 0, are the standard layout and agree with the manual's
  prose. They are convention, not read off the figure.
- **Palette clamping.** Light red's red value comes out above 1.0 and is
  clamped, so its luminance is lower than the table's nominal value. The
  source says this is the chip being asked for more red than the signal can
  carry.

## Not modelled

Nothing is recorded as deliberately left out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the machine and the chip's part number, include
the program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/ti-tms9918/blob/main/crates/emu198x-ti-tms9918/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
