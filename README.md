# Lenovo ThinkBook 14 G8+ AHP on Linux — fixes & setup guide

Everything needed to make this laptop work beautifully on Linux.

**Machine:** Lenovo ThinkBook 14 G8+ AHP (model 21VR), AMD Ryzen AI, Realtek ALC287 HDA codec
**OS:** Ubuntu 26.04 LTS (KDE/Kubuntu), kernel 7.0.0-27-generic, PipeWire 1.6.2

## Fixes

1. [Volume keys don't change speaker loudness](#fix-volume-keys-dont-change-speaker-loudness)

---

# Fix: Volume keys don't change speaker loudness

## Symptom

Pressing the volume keys (F2/F3) changes the on-screen volume from 0–100% in
5% steps, and the OS registers it correctly — but the **actual loudness of the
speakers does not change**. The speakers behave as if there were only two
states: off (at 0%) and full volume (at anything above 0%).

Headphones are unaffected; only the internal speakers have this problem.

## Root cause

The ALC287 codec in this laptop exposes two internal speaker pins:

| Pin | Control | Fed by | Volume control? |
|-----|---------|--------|-----------------|
| `0x14` | "Speaker" | DAC `0x02` | yes (`Speaker Playback Volume`) |
| `0x17` | "Bass Speaker" | DAC `0x06` | **no — mute switch only** |

The pin that drives the loud speakers (`0x17`, "Bass Speaker") is routed by
default to DAC `0x06`, which has **no output amplifier / volume control at
all** (visible in `/proc/asound/card1/codec#0`: node `0x06` has no
`Amp-Out caps`). PipeWire dutifully adjusts `Speaker Playback Volume`, but
that only attenuates DAC `0x02` → pin `0x14`, which is barely audible.

Result: the main speakers always play at full DAC volume, and the only
effective action is the mute switch at 0% — exactly the observed on/off
behavior.

This is the same class of Lenovo ALC287 wiring quirk that the kernel already
fixes on other models with the `ALC285_FIXUP_SPEAKER2_TO_DAC1` fixup
("speaker2-to-dac1"); the ThinkBook 14 G8+ AHP (21VR) is simply not in the
kernel quirk table yet.

## Diagnosis steps (how this was found)

```bash
# Volume slider moves the hardware control just fine:
wpctl set-volume @DEFAULT_AUDIO_SINK@ 30%   # Speaker ctl -> -30.75 dB
wpctl set-volume @DEFAULT_AUDIO_SINK@ 80%   # Speaker ctl -> -5.25 dB
amixer -c 1 sget Speaker

# ...yet audio was audible at normal loudness even with Speaker at -65 dB,
# so the audible path bypasses that control. The codec graph shows why:
grep -A20 'Node 0x17' /proc/asound/card1/codec#0
#   Connection: 4
#      0x02 0x03 0x06* 0x08     <- '*' = currently selected: DAC 0x06 (no volume)
```

## Temporary fix (test, reverts on stream restart / suspend / reboot)

Reroute pin `0x17` to DAC `0x02` (connection index 0) **while audio is
playing** — the driver restores its cached routing whenever the PCM stream
restarts, so apply it mid-playback to hear the effect:

```bash
sudo apt install -y alsa-tools
sudo hda-verb /dev/snd/hwC1D0 0x17 SET_CONNECT_SEL 0
```

With this applied, the volume keys change actual loudness smoothly. Confirmed
working on this machine.

## Permanent fix

Tell the HDA driver to apply the kernel's existing `speaker2-to-dac1` fixup
for the second HDA card (card 0 is the Radeon HDMI codec, card 1 is the
ALC287 — hence the leading comma):

```bash
echo 'options snd-hda-intel model=,alc285-speaker2-to-dac1' | sudo tee /etc/modprobe.d/thinkbook-alc287.conf
sudo reboot
```

After reboot, verify the fixup took effect: `/proc/asound/card1/codec#0`
should show node `0x17` with `0x02*` selected, and the volume keys should
work normally.

## Revert

```bash
sudo rm /etc/modprobe.d/thinkbook-alc287.conf
sudo reboot
```

## Proper upstream fix

The real fix is a one-line kernel patch adding this machine's subsystem ID to
`sound/pci/hda/patch_realtek.c` with `ALC285_FIXUP_SPEAKER2_TO_DAC1`, so it
works out of the box. Until that lands, the modprobe option above does the
same thing.
