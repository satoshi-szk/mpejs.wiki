## [Related issue](https://github.com/WeAreROLI/mpejs/issues/48)

## What we will implement
- instrument.noteOn()
- - Return `note` object
- - Allocate channel dynamically
- instrument.noteOff()
- instrument.updateChannel()
- instrument.clearChannel()
- instrument.clearAll()
- instrument.addEventListener()
- - See `Events` section below
- note.modulate
- note.noteOff

### Options
`forceBend`: Handling the case when the `pitchbend` value is out of range. Note will be released and replaced by a new note.

### Events
- `midimessage`
- `noteon`
- `noteoff`
- `modulated`

## Already implemented
- activeNotes()
- clear()
- processMidiMessage()
- subscribe
- - This can be replaced by `addEventListener`