# Sequencer

<article>

The SB01 features a digital sequencer capable of storing and playing up to 256 steps in different creative patterns.

::: {.prevent-break}
### Tempo Control{.unlisted}
* Adjust the tempo using the `LFO/CLK RATE` knob.
* Connect an external clock signal to the `TRIG` input.
* Synchronize with an external `MIDI` clock.
:::

::: {.prevent-break}
### Sequence Loading

* **Start Recording:** Press the `LOAD` button and enter notes from the keyboard.
* **Stop Recording:** Press the `LOAD` button again.
* **Add Rests:** While recording, press the `REST` button to add an empty step.
* **Add Legato/Slides:** While recording, press and hold the `LEGATO` button while entering notes to tie them together.
:::

### Sequence Live Editing

A previously loaded sequence can be edited in real-time while the sequence is playing.

* **Start Live Edit:** After loading a sequence, hold `SHIFT` and press the `REC` button.
* **Stop Live Edit:** Press `LOAD` or `PLAY` button.
* **Change Event to note-on staccato:** Holding a key when the clock ticks changes the current sequence step to a staccato event.
* **Change Event to note-on legato:** Holding the `LEGATO` button when the clock ticks changes the current sequence step to a legato event if the current event is a note event. The note value is kept as is. Holding a key + `LEGATO` changes the event to a legato event and updates the note to the held key.
* **Change Event to Rest:** Holding the `REST` button when the clock ticks changes the current sequence step to a rest event.
* **Add Legato/Slides:** While recording, press and hold the `LEGATO` button while entering notes to tie them together.
* **Fill Rest Events:** Holding `SHIFT` while holding a key will convert rest events to note events leaving existing note events unchanged.

::: {.prevent-break}
### Sequence Playback

* **Play:** Press the `PLAY` button. The sequence will loop continuously until stopped.
* **Stop:** Press the `PLAY` button again.
* **Reset Function:** Hold `SHIFT` and press the `RESET` button to reset a running sequence to the first step.
:::

::: {.prevent-break}
### Sequence Play Directions

To change the sequencer playback direction, hold `SHIFT` and press or combine any of the three Arpeggiator mode buttons:

1. `UP`: plays the sequence from first note to last
2. `U+D`: play direction reverses after reaching the last note
3. `DOWN`: plays the sequence from last note to first
4. `U+D` + `UP`: caterpillar up mode — the sequence will move two steps forward and one step backward 
5. `UP` + `DOWN`: corner mode — the sequence will repeat the first and last steps before changing direction 
6. `DOWN` + `U+D`: caterpillar down mode — the sequence will move two steps backward and one step forward 
7. `DOWN` + `U+D` + `UP`: plays the sequence in random order

**Tip:** You can switch directions while the sequencer is playing.

Both the `INT` and `EXT` tracks can have independent sequencer directions.

Sequence directions are not retained when storing a sequence.

:::

</article>

---
