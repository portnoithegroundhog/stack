# Stack

Stack is a single-file music composer that runs in your browser. You record a
melody on the computer keyboard, in any scale or temperament you choose, and
Stack builds harmony around it: voices stacked by intervals you set, chords you
can inspect and edit note by note, and exports you can take anywhere.

Live at https://stack.egs3.dev — or open `index.html` in any modern browser.
There is nothing to install and no account. Your work stays in your browser
until you export it.

## Quick start

1. Pick a scale (or type your own step pattern) and a bell note — the note
   degree 1 of the scale sits on.
2. Click **Record from start** and play the keyboard. The four QWERTY rows are
   four octaves of the scale. Click **Stop recording** when you are done.
3. Harmony appears automatically: six voices stacked in thirds above your
   melody, plus two bass voices an octave and two octaves below it.
4. Press **Play whole** to hear it. Toggle voices on and off in the left rail,
   change their intervals, and listen again.
5. Export: WAV for audio, MIDI or MusicXML for other music software, JSON to
   save the whole project and reload it later.

## The scale and keyboard

- **Scale pattern** is a list of step sizes in EDO steps, for example
  `7-7-5-7-5-7-9` in 47-EDO (47 equal divisions of the octave). The steps must
  add up to the EDO number. Presets cover common scales; you can also type any
  pattern of your own, in any EDO.
- **Bell note** is where degree 1 sits. Every other degree is measured from it.
- The on-screen keyboard and your QWERTY keyboard play the same notes. Each
  row is one octave of the scale, so a 7-note scale gives you 7 playable notes
  per row before the pattern repeats an octave up.
- A **click track** (metronome) can run while you record, at any tempo and
  volume. It is only for your ears; it is never recorded or exported.

## Recording

- **Record from start** records new notes from time zero. If a melody already
  exists, the new notes overlap it.
- **Resume recording from last note** starts where your existing melody ends,
  so you can build a song in takes. The button shows the resume time and how
  many seconds remain.
- The timeline holds up to **600 seconds** (10 minutes). Recording stops
  automatically at the cap.
- Every take can be undone: **Undo** removes the last recording or edit.
- Give your song a **track label** before exporting; it becomes part of every
  exported filename.

## The graph and selection

The graph is your song drawn with time across and pitch up. Each note is a
wedge whose tail shows its duration. Harmony voices are drawn in their own
colors; silent voices are ghosted.

- **Click a note** (in the graph or the note list) to select it. The red cursor
  moves to it, and the chord chart shows its chord.
- **Drag on the graph or ruler**, or type start/end times, to select a range.
  Selected notes are marked in the list.
- **Horizontal zoom** spreads time out; **vertical zoom** spreads pitch out.
  Noteheads stay the same size at every zoom. **Fit all voices** grows the
  graph tall enough to show every voice, and you can drag the graph's bottom
  edge to resize it yourself.
- Playback buttons play the whole song, just the selection (with optional
  loop), or just the selected chord.

## The voice stack

Harmony is a stack of voices. Each voice has an **interval from the voice
below it**, shown in the left rail:

- **Degrees** are *intrinsic*: the interval is counted in scale steps, so the
  harmony always stays inside your scale, whatever temperament it is in.
  `deg +2` is a third in any scale.
- **Semitones, EDO steps, and cents** are *standard*: fixed pitch distances,
  the same in every scale. These can take a voice outside the scale, which is
  sometimes exactly what you want.

Rules of the stack:

- Intervals cascade. Change one voice and every voice above it moves with it,
  keeping its own interval from the voice below.
- Silent voices keep their place. Turning a voice off never revoices the ones
  above it, so you can audition any subset — voices 1, 3, 5, 7, say — and hear
  exactly those.
- Your melody is one slot in the stack. Set the **melody slot** to put harmony
  below the melody as well as above it.
- **Presets** set the whole stack at once: thirds up to the octave, fourths,
  fifths (as on a mandolin or violin), octaves, and others. Presets are
  starting points; every interval stays editable afterward.
- Add or remove voices up to 12.

Two **bass voices** — your melody one octave down and two octaves down — are
always generated, in every harmony mode. They have their own on/off switches
and pan sliders. Turn them off if you do not want them; they are made either
way so they are there when you do.

## Basic harmony

If you would rather start from familiar chord shapes, switch the harmony
source to **Basic harmony**: diatonic triads and sevenths, named chord shapes
(sus, add9, 6/9, inversions, and more), interval stacks, parallel thirds,
pedal tones, and other strategies, with a total voice count and direction.

Basic harmony is a starting place, not a fixed output. Every basic voice has
the same interval control as the stack, in the rail and in the inspector, so
you can take a plain triad or seventh chord and bend one voice by cents or EDO
steps into a microtonal chord of your own. **Clear basic interval edits**
restores the plain shapes exactly.

## Editing individual notes and ranges

Select a note, or a range, and the **inspector** shows every voice for that
selection. For each voice you can:

- turn it on or off for just that note or range (melody alone, or one harmony
  voice alone, is allowed), and
- change its interval for just that note or range.

These are exceptions layered over the general recipe. The recipe itself does
not change, and clearing an exception returns the note to the recipe.

## The chord chart

The chord chart explains the selected chord in plain terms:

- the root degree, note name, and frequency;
- every sounding note from low to high, with its scale degree, frequency,
  ratio and cents from the root, and the interval from the voice below;
- the intrinsic formula (for example `1-3-5-7`) and the nearest standard
  chord name, with any deviation in cents stated honestly — in an unusual
  temperament the nearest standard name may be an approximation, and the
  chart says by how much.

You can export the chart as a printable page or plain text, for the selection
or the whole song.

At the very bottom, the **chord summary** lists the key, the scale, and each
different chord in the song once, in order of first appearance, with counts.
**Copy chord summary** puts it on your clipboard, ready to paste into a file
or an MP3 comment tag.

## Arranging: copy, paste, delete

- **Copy selection** copies the notes in the selected range, including
  silence and any per-note edits.
- **Paste insert at cursor** inserts the copy at the cursor, pushing later
  notes later. **Paste insert at end** appends it. Paste repeatedly to build
  verses and choruses. Ctrl/Cmd+C and Ctrl/Cmd+V work too.
- **Delete notes in selection** removes notes and leaves a gap;
  **Delete range + close gap** also pulls later notes earlier.
- Every structural edit is undoable.

## Panning

Each voice has a **pan** slider. **Spread** mode places the melody in the
center and spreads the other voices left and right automatically; **Manual**
mode uses your slider settings. Panning is for listening while you work:
exports stay clean and centered unless you tick **Bake pan into WAV mix**,
which writes a stereo WAV with your panning in it.

## Screen-record layout

**Screen-record layout** rearranges the page for video capture: graph and
chord chart side by side in one screen, with transport controls on top and
everything else hidden. Press **Esc** or **Exit** to return. The layout adapts
to your screen size, and the graph height you set is remembered.

## Exporting

- **JSON** saves everything: scale, melody, recipe, edits, panning, and track
  label. Load it back to keep working. This is your project file.
- **WAV** renders the sounding voices as audio. **WAV stems** render one file
  per voice, bass voices included, for mixing elsewhere.
- **MIDI** and **MusicXML** carry the sounding notes, with pitch bends for
  microtonal pitches, for notation and DAW software. Separate per-voice MIDI
  files are available too.
- Silent voices are excluded from every export. What you hear is what you get.

## Notes and limits

- One melody line is recorded at a time; harmony is generated from it. If you
  want a different line, record it as its own take or its own song.
- The timeline cap is 600 seconds.
- Stack is one HTML file with no dependencies. Save a copy and it will still
  work years from now, offline, in any browser.

## Editing and embellishments

- Prune overlaps per voice (checkboxes), trim/extend a selected note to the
  transport cursor with optional snap to a standard duration.
- Arpeggiate a selected voice note into 2/3/4/6/8 stepping notes; draw notes
  directly on the graph in any voice; delete voices or whole chords.
- Embellishments: strum, grace note (kan), slide (meend), tremolo, trill,
  andolan, kampita, murki. Meend voice / Meend voice in selection glide every
  transition. Copy/paste segments carries embellishments together.
- Named sections export in the JSON and load into Sheet Music Printer 2
  (score2.egs3.dev), which prints meend as a light curve and annotates
  embellishments. Default volume 25%, click subdivisions 1/2/3/4.
