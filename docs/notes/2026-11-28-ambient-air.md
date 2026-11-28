# UP-5: a bound on the light the air scatters, without rays (experimental, off by default)

Ported by hand, not cherry-picked: upstream
[trustno1-coder/VIctory-NVIDIA](https://github.com/trustno1-coder/VIctory-NVIDIA) 6c105a5, as
sanchaton ported it to this tree (sanchaton/leonida-legacy, `feat/ambient-programs-at-run-time`,
e6f0d20). Upstream's `VICTORY_AMBIENT_AIR` is `LEONIDA_AMBIENT_AIR` here. It builds on the stand-in
for the indirect light ([2026-11-27-ambient-estimate.md](2026-11-27-ambient-estimate.md), #122) and
does nothing without it.

## What it changes

Without rays the title's screen probes hold the sky's light indoors, and the air of a room takes
that light too: a veil over the room. With the stand-in on, `LEONIDA_AMBIENT_AIR=<multiple>`
(`crates/leonida-gpu/src/ambient.rs`) follows the title's program that last adds the lamps' light to
what the air scatters (a volume, summed up along the view after it). Right after it, each place of
that volume is bounded to the multiple of the light around: near the eye the room's slow mean, far
off the estimate of the surface seen that way. NaN and infinity there are cleared.

| value | does |
|---|---|
| unset, `0`, or not a positive number | the title's air, as before |
| `<multiple>` | that bound (upstream's README runs `1.5`) |

It needs the estimate: `LEONIDA_AMBIENT` a share, not `constant:`, and a frame's light kept by the
radiance program first.

The program is named at run time like the other two: `air:<program>` in `LEONIDA_AMBIENT_PROGRAMS`,
the 16-digit shader hash the log's "first bind" lines print, or a name its container holds (8
characters or more). What is bound at the air's place is checked before anything is recorded: an
unordered view of a volume in the expected format. When it is not, it logs that once and records
nothing.

With it, only the resolve's passes get the depth's table. The radiance program's passes never read
it, and before this they got the radiance image's view in that place.

## Measured

Not in a run yet. `cargo test -p leonida-gpu ambient` on an RTX 3060 Ti 8 GB, driver 621.24: the six
passes compile with the system's compiler and the host takes their pipelines.

To measure: against the stand-in alone (#122), in the scene where, with the stand-in on, looking
straight at a sunbeam through a window washed the picture out until the camera turned away. Whether
this bound fixes that is not known.

## What it risks

- Too low a multiple takes light from the air that the title meant to be there, such as shafts of
  sunlight or the haze around lamps.
- A title build that moves the volume in that table leaves it doing nothing (logged once).
- Like the stand-in, it records on the title's list right after the program's dispatch and replaces
  the list's compute root signature and pipeline; the next dispatch binds the title's again.

## How to try it

Add `LEONIDA_AMBIENT_AIR=1.5` and an `air:` entry in `LEONIDA_AMBIENT_PROGRAMS` to the opt-in
profile that has the stand-in, in `gpu-profiles.local.json`. The program comes from your game: keep
it in that file, never in a commit, an issue or a post. Compare `scripts/measure-run.ps1` runs of
the stand-in alone and with this added, twice each, with `-Profile` naming every profile in both.
