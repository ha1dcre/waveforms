# Tape Waveforms

See the audio in your Tape clips, including recordings you made before installing the pack. Tape Waveforms runs on the OP-1 Field with Open Field and OS 1.7.3. It works with the standard four-track layout and the optional 8 Tracks pack.

## Install

1. Download the pack. [Download Tape Waveforms](https://github.com/ha1dcre/waveforms/releases/latest/download/waveforms.pack)
2. Turn on the Field and connect it over USB. Open the installer in Chrome and choose **Connect**. [Open Field installer](https://lap0573.github.io/open-field/)
3. Under **Packs**, use **+** to add `waveforms.pack`. Send the changes, confirm on the Field, and let it restart.

## Read the waveform

Press `Tape` and select a track. The selected lane expands to show both channels of the audio inside its visible clips. The clip under the playhead turns red. Neighboring clips use blue, ochre, and gray. Light-gray ticks mark clip boundaries, including cuts where the clips touch.

![Red active clip next to blue and ochre clips in Tape](images/active-clip.png)

The waveform loads near the playhead first and fills in as you scroll. Press `Stop` or switch back to a recently viewed reel to reuse peaks still held in memory.

## Cut and record

Use the usual `Scissors`, `Lift`, and `Drop` keys. Waveforms refresh when the audio changes. During forward recording and overdubbing, a red waveform follows the playhead. Press `Stop` to see the finished take. The live display samples the recorder’s audio from memory as you play.

![Live red waveform during an overdub](images/live-recording.png)

## Compatibility

Tested on the OP-1 Field. Emulator checks also covered existing recordings, four- and eight-track layouts, track switching, cuts, lifts, drops, and overdubs.

Tape Waveforms is distributed as a compiled pack. Install Open Field separately. [Open Field project](https://github.com/LaP0573/open-field)
