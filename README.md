# Tape Waveforms

See the audio in your Tape clips, including recordings you made before installing the pack. Tape Waveforms runs on the OP-1 Field with Open Field and OS 1.7.3. It works with the standard four-track layout and the optional 8 Tracks pack.

## Install

1. Download the pack. [Download Tape Waveforms](https://github.com/ha1dcre/waveforms/releases/latest/download/waveforms.pack)
2. Turn on the Field and connect it over USB. Open the installer in Chrome and choose **Connect**. [Open Field installer](https://lap0573.github.io/open-field/)
3. Under **Packs**, use **+** to add `waveforms.pack`. Send the changes, confirm on the Field, and let it restart.

## Read the waveform

Press `Tape` and select a track. The selected lane expands to show both channels of the audio inside its visible clips. The clip under the playhead turns red. Neighboring clips use blue, ochre, and gray. Light-gray ticks mark clip boundaries, including cuts where the clips touch.

![Red active clip next to blue and ochre clips in Tape](images/active-clip.png)

Waveforms loads near the playhead first. When Tape is stopped, it also fills a short range beyond the visible clip. Recent peaks are saved per reel and can reappear after a restart. If the reel identity, clip layout or audio block map has changed, Waveforms reads the audio again.

## Cut and record

Use the usual `Scissors`, `Lift`, and `Drop` keys. Cuts update the seams immediately. Drops and overdubs refresh the affected audio blocks so other peaks can stay visible. During forward recording and overdubbing, a red waveform follows the playhead. Press `Stop` to see the finished take. The live display samples the recorder’s audio from memory as you play.

![Live red waveform during an overdub](images/live-recording.png)

## Taller edit lane

The selected lane is 17 pixels tall in **Normal**. To get more room while editing, open **Settings → Packs → Waveforms** and set **Edit height** to **Tall**. The selected lane expands to 29 pixels and the other tracks remain visible as narrow strips.

![The selected Tape lane in Tall mode with colored clips and cut markers](images/tall-edit-lane.png)

## Compatibility

Tested on the OP-1 Field. Emulator checks also covered four- and eight-track layouts, cuts, lifts, drops, overdubs, and cache recovery across restarts.

Tape Waveforms is distributed as a compiled pack. Install Open Field separately. [Open Field project](https://github.com/LaP0573/open-field)
