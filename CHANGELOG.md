# PianoToLife — version history

Every version, the newest first. The [README](README.md) shows what PianoToLife does today.

## 11.9.8

**11.9.8: MAGIC VIEW writes a recording as a real engraved score, with its bars found by listening; with the score of the piece, every part is on the same bars; and what has been read is kept when you close PianoToLife.**

- **MAGIC VIEW - an engraved score, even without the .mxl**: PIANO, VOICE, OTHER, BASS and the ALL views are now drawn like a printed score.
  - Triplets, sextuplets, thirty-second notes and short grace notes are written as such.
  - It is a reading of the sound: some notes and some bars can still be wrong. With the score of the piece (IMPROVE WITH SCORE), the piano is
    written as in the score.
- **The bars are found by listening to the recording**, with a new model, even when the playing is free.
  - The bar button opens a menu: AUTO, 4/4, 3/4, 2/4, 2/2, 6/4, 3/8, 6/8, 9/8, 12/8, or **No bars** (the notes as they are played). Your
    choice is kept for each piece. When AUTO is wrong (a slow 6/8 is often heard as 3/4), choose the bar there.
- **IMPROVE WITH SCORE follows the pianist better**: chords repeated several times, long trills, a repeat played but not written in the score,
  an orchestra playing alone before the piano. A piano written as two instruments (one for each hand) is read too.
  - **In the ALL views, all the parts are on the bars of the score**, with its bar numbers.
  - The score is kept for each piece: change piece, come back, it is still there.
- **The MIDI player's VIEW uses the same bars**: a take played without a metronome is written in better bars.
- **SCORE VIDEO of a take played over a recording**: mute the piano of a concerto, record yours with REC, and the video can have your piano
  **and the orchestra**, with the score following your playing.
- **What has been read is kept on the disk**: chords, notes and bars are no longer read again each time you start PianoToLife. The first time a
  piece is opened in this version, some of it is read once more.
  - **Read the piece again** (right-click on IMPROVE WITH SCORE) starts the notes and the bars afresh.
- **A bar to move in the piece**, right of the time, in MAGIC VIEW and in VIEW: click or drag.
- **Fixes**:
  - MAGIC VIEW could go on showing the reading of the whole recording once the stems were there: it now looks for them again when it opens, at
    PLAY and at STOP.
  - Scores with repeats lost some 8va signs, pedal marks and hairpins in IMPROVE WITH SCORE and in SCORE VIDEO; 15ma was drawn as 8va.
  - In the SCORE window, many ties at the start and at the end of a line were missing.

**Credits (11.9.8)**: the beats and the bars are found with the model "Beat This!" of Francesco Foscarin, Jan Schlüter and Gerhard Widmer
(ISMIR 2024, Institute of Computational Perception, JKU Linz, MIT License), converted to the ONNX format. Full text:
Stems/THIRD_PARTY_LICENSES.txt, installed with PianoToLife.

## 11.9.7

**11.9.7: mute the lead singer and keep the backing vocals; the scores of your concert in one list, the last page turned opens the next piece; and your recent playlists in one click.**

- **KEEP BACKING** (MEDIA, at the right of the singers' line, or right-click on MUTE VOICE): the lead singer goes, **the backing vocals stay**.
  - Nothing is separated again: the pieces you have already separated have it at once.
  - PianoToLife finds the backing vocals at the left and right of the stereo picture, so it depends on the mix: no effect on a mono
    recording, and backing vocals placed in the middle go with the lead. A little of the lead's reverb can be heard.
- **SCORE - LIST: the scores of a concert, in their order** (.mxl and PDF together). Turn past the last page: the next piece opens. Go back
  from the first page: the piece before opens at its last page. The window shows what comes next.
  - Several lists, each with its name. The same pedals and page turners as for the PDF pages.
- **SCORE - from the score to its PDF, at the same bar**: the PDF button opens the page of the bar you are at, and lights that bar for two
  seconds. The same bar is there when you come back.
- **MAGIC VIEW - NAMES**: the names of the notes far from the staff (C, D, E...), from the second ledger line on, as in SCORE. Also in the
  MIDI player's VIEW, and in the PDF of EXPORT.
- **MAGIC VIEW - VOICE reads voices with a lot of reverb better** (a hall, a church, an old recording): more right notes, with a few more
  extra ones. The other voices are read as before. Each piece already read is read again once.
- **Recent playlists** (after a user's request): the last five playlists or folders opened are in the LOAD menus of MEDIA and of the MIDI
  player.
  - **Clear the recent files and playlists** empties the lists in one click (SCORE has it too; your favorites stay). No file is touched.
  - **Clear the playlist (unload)**, now in LOAD MIDI too: nothing comes back at the next start.

## 11.9.6

**11.9.6: any PDF on your piano, even a scan - up to 8 pages at a time, turned with a Bluetooth page turner, a MIDI pedal or the piano's left pedal, with your fingerings written on them. And the PDF scores PianoToLife reads now have their dynamics, trills and pedal, and the voice above the piano.**

- **SCORE - any PDF, page by page**: a scan, or a PDF whose notes cannot be read, opens as its own pages. PianoToLife does not follow
  your playing there: you turn the pages.
  - **1, 2, 3, 4, 6 or 8 pages** at a time (8 on a wide screen: two rows of four), or **half a page** across the whole window, with notes
    about twice as large. The white margins are left out. A cover can stay alone, so that 2-3, 4-5... are side by side.
  - **Turn the pages** with a Bluetooth page turner (in its Page up / Page down mode, from any window of PianoToLife), a button or a
    pedal of your MIDI controller, the left pedal of your piano, the keyboard, the wheel or a click. **One page at a time**: the page
    already played changes, the others stay.
  - **Write on the pages** (EDIT): fingerings, words, colours, glasses. The PDF itself is never changed.
  - For a score PianoToLife has read, the **PDF** button goes from the score to the pages of the PDF and back.
  - A PDF opens again at the page where you left it.
- **SCREEN**, in the score's window: full screen (Esc: back), or another screen.
- **PDF scores: much more is read.** Dynamics, hairpins, cresc. and dim., trills, mordents, turns and the pedal are read and drawn.
  - Of 1,263 PDF scores that 11.9.5 refused, 1,237 are now read: PianoToLife knows the signs of music by their shape, even in a font it
    has never seen.
  - Triplets written without their 3, and bars where a rest is missing, are set the likeliest way. About 6 % of the bars are still
    listed to check; a bar that is not listed can still hold a wrong note.
  - A score already made from a PDF by an older version is made again by itself when you open it (its PDF beside it, and the score not
    changed in another program). Your annotations are kept.
- **The voice, or an instrument, above the piano** in the score's window: the staves are set together, note under note.
- **NAMES**: the names of the notes far from the staff (C, D, E...), from the second ledger line on.
- **Standalone - your sound card is remembered** (fix, after a user's report): the card chosen in Options was saved only at the very end of
  the closing, and could be lost when Windows restarted. It is now saved at once, and a card that takes its place (yours
  switched off or busy) is never kept instead of yours.
- **Sampler Manual**: no need to rename your samples first. Drop the folder as it is; rename only what is not where it should be.

**Credits (11.9.6)**: the shapes of the signs of music come from the fonts Bravura (Steinberg), Finale Maestro (MakeMusic), Leland
(MuseScore), Leipzig (RISM), Gootville (Grzegorz Pruchniakowski) and Sebastian (Florian Kretlow and Ben Byram-Wigfield), all under the
SIL Open Font License 1.1: [Score-fonts-OFL.txt](https://github.com/owfrappier/PianoToLife/blob/main/Score-fonts-OFL.txt).

## 11.9.5

**11.9.5: drop a folder of piano samples whose keys are numbered from 1 to 88, and play it: PianoToLife finds the keys, the velocities and the round robins by itself. AUTO KEY hears the lowest notes better, and your sound can be exported at -12 LUFS for TikTok.**

- **SAMPLER - keys numbered from 1 to 88** in the file names (1 = A0, 88 = C8, as a piano tuner counts): recognised when you
  drop the folder, and checked against the sound. Before, these numbers were read as MIDI notes: the whole piano was 20
  semitones too low.
  - Several takes of each key (`48.wav`, `48(2).wav`, `48(3).wav`...): PianoToLife compares their levels, finds which ones are
    **velocities** and which ones are **round robins**, and keeps one take for each velocity (REP gives every strike its own
    variation). When it is not sure, it keeps them all, from the softest to the loudest.
  - Tried on a free piano of 1894, 1,320 recordings: 88 keys, 5 velocities, 3 round robins, found from the files alone.
- **SAMPLER - AUTO KEY, the lowest notes**: on a piano, the fundamental of A0 is often weaker than its harmonics, and A0 could be
  heard as E2. PianoToLife now looks for the real note below, even on a piano whose bass is out of tune. On the same piano,
  1,317 samples of 1,320 are placed on their key by their sound alone (1,264 before).
- **SAMPLER - samples without a note in their names**: when you drop 12 samples or more and their names give no key, they are
  placed by their sound, even with AUTO KEY off. Before, they all fell on one key.
- **-12 LUFS (TikTok)**: a new level in **Normalise** of BOUNCE and SCORE VIDEO, and in **LEVEL** of the MEDIA player. It is one
  gain on the whole sound, never a limiter: the dynamics of your piano are kept. When the peaks do not allow -12 LUFS, the
  sound stays under the true-peak ceiling and BOUNCE tells you the level reached: a piano alone is often far below, a full
  arrangement comes close.

## 11.9.4

**11.9.4: open your sheet music as a PDF, write your fingerings on it, play it - PianoToLife reads the PDF scores made with a notation program, lets you annotate them, and keeps your favorites at hand.**

- **SCORE** (it was .MXL, right of MIX) opens a MusicXML score as before, or now a **PDF score**: a PDF made with a notation program
  (MuseScore, Sibelius, Finale...) holds its notes, and PianoToLife reads them by itself, on your computer, in less than a
  second: notes, rhythm, 8va, repeats and codas, tempo, chord names. Beside the PDF it writes the score as **.mxl** and the piece
  as it is played as **.mid**.
  - When it has read the score, it **lists the bars to check** (their durations do not add up) and says what it repaired. On
    124 PDF scores tried, about 4 % of the bars were listed; a bar that is not listed can still hold a wrong note: listen to it.
  - Not read: scans (a picture of a page: PianoToLife says so), PDFs made with LilyPond or Logic, and in
    every PDF the slurs, the dynamics, the fingerings and the words.
- **Write on your score**: **EDIT**, in the score's window.
  - **FINGERS**: type 1 to 5, the finger is written and the next note is ready - a whole line is fingered as fast as you
    type. Space: skip; Backspace: go back; Up / Down: the other hand. Click a note, or **play it**, to go there.
  - **TEXT**: a few words on a note. **COLOUR**: bars in green, pink or blue. **GLASSES**: watch out! **UNDO**.
  - Each mark belongs to its note: it stays right with any number of bars a line. All is kept in a small file beside the
    score (.annotations.json); the score itself is never changed. The marks show in the score's window only, not in the
    videos nor in the exports.
- **Favorite scores**: the star beside OPEN SCORE... The SCORE menu shows your favorites and the last ten scores opened.
- **IMPROVE WITH SCORE** (it was IMPROVE WITH .MXL) in the MIDI view and in MAGIC VIEW, and **SCORE VIDEO**, take a PDF score too.
- **The repeats are followed** when a score is set on a recording or on a MIDI (IMPROVE WITH SCORE, SCORE VIDEO): repeat signs,
  1st and 2nd endings, D.C., D.S., coda. Before, a piece with a repeat could be right at its start and at its end, and
  stretched in between. The score is tried with its repeats and without them, and the better one is kept.
- **VOICE in MAGIC VIEW: about half as many notes a semitone off.** The pitch was read a third of a semitone too high. Measured
  on 11 songs against their scores: 460 -> 248 notes a semitone off, 194 -> 12 in a wrong octave. Notes sung in one breath are told apart. No need to separate your pieces again.
- **A key change is written** on the staves of MAGIC VIEW and in EXPORT: the new key signature at its bar, the notes and the
  chords spelled in the key of the moment.
- **The PIANO staff no longer disappears** in ALL when the piano is silent for more than half of the piece.

**Credits (11.9.4)**: the PDF files are opened with PDFium (Google and contributors, BSD licence); its licences are installed
with PianoToLife (Stems/PDFIUM_LICENSES.txt).

## 11.9.3

**11.9.3 - recommended update, important fixes: the standalone no longer falls to a tiny audio buffer when the audio interface changes; in the SAMPLER, a repeated note no longer sounds hollow and the layers of a key are really in phase; scores without piles of ledger lines.**

- **Standalone - the audio buffer** (fix): going from one audio interface to another could set the buffer to the smallest size
  the new one offers (16 samples), with crackles. Each interface now **keeps its own size**; one never seen before starts at
  256 samples (512 at 88.2 / 96 kHz), or the nearest it offers. A size you choose yourself is always kept, even a very small one.
- **SAMPLER - repeated notes** (fix): a key struck again while its previous strike was still sounding could sound hollow, like a
  flanger, above all when the layers of the piano are close to each other. The earlier strike is now lowered according to the
  new one: a lot under a strike as loud or louder, as before under a softer one. With the pedal and without it.
- **SAMPLER - ALIGN ATTACKS** (fix): the layers of one key are now always put **in phase** with each other (before, only with
  XCOLOR on, and not always). On a piano of 88 keys and 8 layers, 12 pairs of neighbouring layers out of 616 stay badly set,
  instead of 229. **Your sets sound as before until you align them again**: click ALIGN ATTACKS twice (the original attacks,
  then the new alignment), then save.
- **SAMPLER - XCOLOR** plays two layers together, that must be in phase: when they are not, PianoToLife now proposes ALIGN
  ATTACKS as you turn XCOLOR up, and the ALIGN ATTACKS button stays orange until it is done.
- **Scores without piles of ledger lines**, after a user's remark:
  - the score written from a MIDI file or a take now has its **8va and 8vb**, and a change of clef when a hand stays far on the
    other one's side;
  - 8va and 8vb on every staff of the MIDI view and of MAGIC VIEW, less systematic than before: a chord with two notes or more
    in the staff is written normally, and the sign keeps to its passage;
  - in the page and in the .MXL reader, an 8va that goes past the end of a line is written again on the next one;
  - a score you load (.MXL) keeps its publisher's writing.
- **IMPROVE WITH .MXL** (fix): a wrong file no longer blocks the button; a right-click always opens its menu (back to the notes).

## 11.9.2

**11.9.2: the scrolling score keeps its clefs, key and time signature in view; the lyrics under the voice in MAGIC VIEW; a window that tells by how much to lower a hosted piano that is too loud; a better layer detector.**

- **The scrolling score** (SCORE VIDEO, the MIDI view's SCORE, the engraved piano of MAGIC VIEW), after a user's suggestions:
  - the **clefs, the key and the time signature stay at the left** while the music scrolls; they change when the music
    reaches a change of key, time or clef;
  - the **bar lines** are thicker and brighter, and the changes of key, time and clef are easier to see coming;
  - a change back to a key without sharps or flats is now written (naturals), also in the page and in the .MXL reader.
- **MAGIC VIEW - the lyrics under the voice**: when the piece has its lyrics (LYRICS), each word is shown under the VOICE
  staff at the time it is sung, the word being sung in red - in **ALL**, in **ALL 2**, and in VOICE with STAFF. The lyrics
  are those shown by the karaoke (with your corrections and OFFSET). On the screen only: EXPORT never contains them.
- **SCORE VIDEO, clearer**: the lists that do nothing in the view chosen are greyed (**Page** when the score scrolls,
  **Where** with the page), and their tooltips say what they are for. The **preview** in the MIDI view is now drawn at your
  screen's full sharpness (Retina).
- **A hosted piano that is too loud**: two seconds after you stop playing, a window says how high it goes and **by how many
  dB to lower it in the piano itself** - or that its sound arrives already distorted, which PianoToLife cannot repair.
  **TEST AGAIN** checks the new level. Once a piano, never while you play; it can be hidden for good.
- **Layer detector**: pianos whose notes do not start at a perfectly regular instant were read as having a layer at every
  velocity (126 found on one of them, 8 in reality), with a false round robin warning. Their real layers are now found,
  and **Capture** strikes in the middle of each. If the detector used to give you far too many layers, capture that piano
  again.

## 11.9.1

**11.9.1: the score video in many presentations, from the most classic to the most artistic; a preview of the video in the MIDI view; a velocity offset for the MIDI player; whole scores in view.**

- **SCORE VIDEO - many presentations, from the most classic to the most artistic**: the score scrolling in white on
  black with each note lighting as it is played, the same on paper, over the falling notes and the keyboard... and now:
  - **View > The page**: 2, 3 or 4 bars of the score, still, as on a printed page; a vertical line goes through them at
    the pianist's own pace (rubato included). When the line reaches the middle of the picture, the first bar leaves and
    the next one comes in - so there is always music to read ahead of the line. Alone, or **over the falling notes and
    the keyboard** (on a phone picture, 1080 x 1920, the notes take all the room under the line of score). It needs a
    score with bars: the MusicXML of the piece, or the one written from the notes (not "as played").
  - **Where > 2, 3 or 4 bars already played stay on the left** of the scrolling score. When these bars would not fit in
    the width (a phone picture, a piece with long bars), the score is drawn smaller.
- **A preview of the video in the MIDI view**: SCORE (the STAFF button) now shows the presentation chosen for the video -
  its view, where the notes appear, its background. In the SCORE VIDEO window, View, Where, Background and Page act at
  once on the view behind the window, and a new **PREVIEW** button, beside Export, keeps your choices and shows them
  without writing a file. (The view keeps its own falling notes: of "the page over the falling notes" it shows the page.)
- **VEL +/- - a velocity offset for the MIDI player** (MIDI view, after TRANSPOSE; -40 to +40, double-click: 0): added to
  the velocity of every note the player sends - a take recorded too soft or too loud on another keyboard plays at the
  right level on your piano. The file is not changed and the keyboard you play is not touched. The VELOCITY colours, a
  BOUNCE and the sound of SCORE VIDEO follow it. Also in the BOUNCE window and under a right-click on PLAY ("Transpose,
  tempo and velocity of the MIDI player..."); not kept when PianoToLife is closed.
- **The whole score in view**: in a piece that goes very low or very high (many ledger lines under the bass staff), the
  lowest notes were cut in SCORE VIDEO over the falling notes, in the MIDI view's SCORE and in the engraved piano of
  MAGIC VIEW. The score now takes more of the picture first, then is drawn a little smaller: nothing is cut.
- The licence of the Bravura music font (SIL Open Font License 1.1) is now also in the third-party licences file
  installed with PianoToLife.

## 11.9.0

**11.9.0: scores everywhere - a score that follows you while you play, engraved scores in the MIDI view and in MAGIC VIEW made exact with the MusicXML of the piece, a video of the score playing, TEMPO and TRANSPOSE for the MIDI player; stems that work on compressed sources.**

- **.MXL - a score that follows you** (new button, right of MIX): a MusicXML score (.mxl, .musicxml, .xml) in its own
  window, in lines like a printed page, on the screen you choose (right-click the button once it is open). The bar you
  are playing is found from the notes you play and the page moves on by itself: the line you play stays second on the
  page and all moves up one line when you reach the next. **Bars a line** (a maximum: a line too tight to read gives its
  last bar to the next one), **lines** on the page (fewer lines, larger staves) and **transpose**: the score rewritten in
  another key, with its key signature - play it in that key and the page still follows you. The part shown when the file
  has several (the piano by default; a part on one staff is drawn on one staff). A click on a bar: you are there. The
  wheel: look elsewhere. For live playing: it needs the notes of a MIDI keyboard. Not drawn yet in this window: slurs,
  and the ties, pedal lines and hairpins that run from one line to the next; one part at a time.
- **SCORE VIDEO** (in the MIDI view and in MAGIC VIEW): a video of the score appearing as it is played - engraved by
  PianoToLife, the staves fading ahead of the music, each note lighting at the instant it was played (an arpeggio note by
  note). With the MusicXML of the piece, set on what was played; or with no score at all: written from the notes, on the
  bars of the MIDI file, or on beats found from the notes when you played freely (a bar of 3 or of 4 found; half or double
  tempo, or "as played": the notes at their instants, no bars). **View**: the score, the score over the falling notes and
  the keyboard, or notes and keyboard alone. **Where**: the notes appear on the right, in the centre or on the left.
  **Background**: white on black, or black on white (to lay the white on black one over another video, use your editor's
  "Screen" blend mode). 1280 x 720, 1920 x 1080 or 1080 x 1920 for a phone; .mov (the sound as bounced, lossless) or .mp4
  (AAC). The sound: your MIDI bounced through your piano with BOUNCE's own settings (MIDI view), or the recording (MAGIC
  VIEW). **On the Mac nothing to install. On Windows SCORE VIDEO needs FFmpeg**: in PowerShell,
  `winget install -e --id Gyan.FFmpeg`, then start PianoToLife again (it finds it by itself).
- **The MIDI view (VIEW)**: **STAFF** now goes STAFF, **SCORE**, off - SCORE is the engraved score scrolling above the
  falling notes (drag it with the mouse to move in the piece). **IMPROVE WITH .MXL**: the score of the piece, set on your
  playing, instead of the one written from the notes. **TEMPO** (40 to 150 %) and **TRANSPOSE** (-12 to +12): the MIDI
  played, shown and bounced slower, faster or in another key, the score written in that key - to work a piece. Both are
  also in the BOUNCE window and under a right-click on PLAY ("Transpose and tempo of the MIDI player..."); they are not
  kept when PianoToLife is closed.
- **MAGIC VIEW - IMPROVE WITH .MXL** (piano, or piano + voice; once the first analysis is done): give the score of the
  piece and the piano is shown as it is written, engraved, set on the recording - also for a song written once and
  played several times (repeats, verses): the place of each bar of the recording is found in the score from the notes,
  the repeat signs and the lyrics in time. In the ALL views the engraved piano is shown under the other staves; it
  follows TRANSPOSE, can be dragged with the mouse, and is dropped as soon as the piece changes.
- **MAGIC VIEW - PIANO SOLO**: a recording of a piano alone is read without separating it (click PIANO when the piece is
  not separated).
- **BOUNCE** asks its settings first, then the file (it used to ask the file first).
- **STEMS on compressed sources**: when the top of a source is cut (a streaming video, a low bit rate: nothing above
  15 - 16 kHz), the separation used to leave the drums in OTHER. The missing top is now filled before the separation
  and taken out again after it: the drums come out as from a good source. A lossless source is not touched. The folder's
  heads.txt says what was done (`fill:`), which model and which program made the stems.
- **REDO STEMS**: when a piece's stems were made by an older version or another model, STEMS READY becomes REDO STEMS
  (amber) - offered, never forced; the lyrics are kept. Right-click STEMS READY: the stems folder, REDO STEMS.
- **XCOLOR without beating** (sampler): the two layers blended by XCOLOR now play together during the attack only, then
  the stronger one carries the note alone - long notes no longer waver.
- **A freeze fixed**: the window no longer waits for the hosted piano while it is busy (seen with a large hosted piano
  after a capture followed by AUTO CAL).
- **The MEDIA option**: it now also holds **VIEW** (the MIDI player's view) and **.MXL**, and its price goes down to
  **19 EUR or 19 USD** (it was 29). There is no demo any more: MEDIA, VIEW and .MXL open the MEDIA window until the
  password is entered. If you already have the password, nothing changes for you. VIEW was free until 11.8.2: it is now
  part of the option, with everything added to it in this version.

**Credits (11.9.0)**: the scores are drawn with the Bravura music font (Steinberg Media Technologies GmbH, SIL Open Font
License 1.1), unmodified; its licence: [Bravura-OFL.txt](https://github.com/owfrappier/PianoToLife/blob/main/Bravura-OFL.txt).

## 11.8.2

**11.8.2: stems about twice as fast on the Mac; MAGIC VIEW reads strings and bass lines far better, shows its progress and writes cleaner scores.**

- **STEMS on the Mac's graphics card**: the same separation model, now run by ONNX Runtime with CoreML on the GPU -
  a 4 min 50 s piece separated in 1 min 30 s instead of 2 min 48 s on a Mac mini M2 Pro, with the same sound (and it
  stays fast on 7-minute pieces). The very first separation takes 1 to 2 minutes more, once only, while the Mac
  prepares the engine ("Preparing the separation for this Mac"). If it cannot run, the previous engine takes over by
  itself. On the Mac, FAST and QUALITY now take the same time. Windows unchanged.
- **MAGIC VIEW - OTHER and BASS also read by the piano model**: OTHER keeps the notes it read and adds the model's -
  fast string lines and rhythmic accompaniments are now seen (on an orchestral string piece, against a reference
  transcription: notes found 26 % -> 55 %); legato violins and guitars as before. BASS is read by the model one note at
  a time: repeated bass notes are no longer merged (the same piece: 18 % -> 53 %; a pop bass line 75 % -> 77 %). The
  model's notes are kept with the stems.
- **MAGIC VIEW reads ahead**: once a piece is in the media player with its stems, its parts are read in the background
  (after CHORDS), so MAGIC VIEW opens with its notes ready; another piece before the end: that reading is given up.
- **The reading's progress**: "Reading the notes: OTHER (4/4) 45 %" and a bar while a part is being read.
- **The score**: 8va / 8vb on the piano's staves and OTHER's when a passage stays high or low; OTHER's two staves split
  at middle C; a piano note that would need two ledger lines or more toward the other staff is written on that staff
  (in its hand's colour); stems and beams no longer point into the space between the two staves - nothing collides
  there any more.
- **VOICE**: a pitch held over several notes keeps one name, and a note between two keys follows the key of the
  chords around it (on a sung voice against its score: semitone errors 34 -> 28).
- **BOUNCE ALL**: the piece number, the total and the time left while each piece is bounced. **Pedal CC64**: the label
  no longer moves with its value.

**Credits (11.8.2)**: the stems on the Mac - the same MVSep Mega model (ZFTurbo, MIT), converted to the ONNX format,
run by ONNX Runtime (Microsoft, MIT) with Apple's CoreML. Full texts: Stems/THIRD_PARTY_LICENSES.txt.

## 11.8.0

**11.8.0: real transcription models for the notes - PIANO and VOICE read far more cleanly; chords checked on the piano; a more natural release.**

- **MAGIC VIEW - PIANO read by a piano transcription model** (Q. Kong et al., see the credits below), on the Mac's GPU
  and, on Windows, on a dedicated graphics card (an NVIDIA RTX, an AMD Radeon) or else the processor: far fewer notes
  made up, chords and fast passages kept (up to 90 % of the notes found and right on a Chopin nocturne). Measured: 4 min
  50 s of piano read in 23 s on a Mac mini M2 Pro, a 4 min 22 s piece in about 18 s on a laptop with an RTX 5050. Read
  once, then kept with the stems. When the model cannot run, PIANO reads as before.
- **MAGIC VIEW - VOICE read by a singing transcription model** (S. Yong, L. Su, J. Nam, see the credits below): where
  each sung note starts and ends, its pitch measured on the voice itself. On a real sung voice against its score (344
  notes): right notes 251 -> 261, notes too many 148 -> 35. Held notes are no longer cut on their vibrato.
- **The score**: eighths rather than sixteenths tied over the beat, a beat a sixteenth off written in eighths; the key
  signature is always CHORDS' key again; in the ALL views no note is cut any more at the edge of its staff (the room of
  the highest note); MAGIC VIEW (MEDIA) on two lines - IN, OUT, RESET, LOOP, the time and what it is doing on the second.
- **CHORDS**:
  - **checked on the piano**: after the chords read from the sound, the piano's notes are read in the background and the
    diminished chords the sound hides (a dim7 under the bass's harmonics, arpeggiated or Alberti diminished chords) are
    shown under the chord in orange; **BEST** keeps one name, the piano's where it found one.
  - the key is no longer taken for its dominant; diminished chords are no longer a beat late.
  - the piece's time (1:20 / 4:50) beside the key, the tuning and the tempo; MAGIC VIEW too.
- **Release realism improvement**: the dampers stop each partial at its own pace - the felt sits about a fifth of the
  string from its end, so a partial with a node there (often the 4th or the 5th) rings on a moment after the key is
  released, the 2nd and 3rd go faster. SAMPLER: on the note itself; HOST: on the strings PianoToLife adds (resonance,
  strings caught by the pedal).
- **CLEAN PIANO** on, at 100 %, at each start; MAGIC VIEW's OTHER is read at the CLEAN PIANO strength you play.
- **MAGIC VIEW's reading settings** start from their defaults at each start (PIANO 15 %, VOICE 100 %, OTHER and BASS 50 %).
- **MEDIA player**: the date and time in the window's bar.

**Credits (11.8.0)**: piano notes by the model of Qiuqiang Kong, Bochen Li, Xuchen Song, Yuan Wan and Yuxuan Wang,
"High-resolution Piano Transcription with Pedals by Regressing Onset and Offset Times" (IEEE/ACM TASLP 2021), weights
under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) (zenodo.org/record/4034264), converted to the ONNX
format, used with Qiuqiang Kong's permission for commercial use. Sung notes by the model of Sangeon Yong, Li Su and
Juhan Nam, "A Phoneme-informed Neural Network Model for Note-level Singing Transcription" (ICASSP 2023), MIT License,
converted to the ONNX format. Both run by ONNX Runtime (Microsoft, MIT); on Windows with DirectML. The release's
partial-by-partial damping follows the physical model published with Resonant Grand (MIT). Full texts:
Stems/THIRD_PARTY_LICENSES.txt.

## 11.7.6

**11.7.6: better chords and far better notes - CHORDS' GRID, motifs and tempo; MAGIC VIEW's VOICE, PIANO, BASS and OTHER read anew; DRUMS back in the stems; LIGHTS in time with the light rig.**

- **MAGIC VIEW - the notes, measured against reference scores**:
  - **VOICE**: each note starts on its own attack (it was found ~70 ms late), a syllable sung again on the same pitch is
    a new note, the pitch measured along the note (no more held notes read half a semitone low) - sung melodies:
    23 % -> 91 % of the notes found and right.
  - **PIANO**: repeated chords no longer swallowed, the octave "ghosts" (a harmonic read as a note) left out: 61 % ->
    72 % (Chopin's E minor prelude 59 % -> 77 %).
  - **BASS**: its notes in time (they came 50 ms late): 42 % -> 70 %.
  - **OTHER** (strings, guitars, synths): its own defaults, the slow attacks of a pad found, and - with a DRUMS stem -
    read without the drums: 38 % -> 69 % on a test arrangement (violins, pizzicati, guitars, pad, drums).
  - **The key signature**: CHORDS' key, unless another one needs clearly fewer accidentals on the notes shown (no more
    right notes each with a natural).
  - **Four ALL views**: **ALL** (VOICE, PIANO, OTHER, BASS), **ALL 2** (no OTHER: its bass kept on the BASS staff when
    there is no bass stem), **ALL 3** (VOICE, PIANO, BASS on one grand staff), **ALL 4** (every part on one grand
    staff, the former ALL 2). EXPORT follows the view.
- **CHORDS**:
  - **sus chords** without a clear bass (a bass going down) when the third is really missing (C#m -> G#sus4).
  - **tempo** shown beside the key and the tuning (our beats around the playhead).
  - **motifs**: a series of 3 to 8 chords heard again gets a soft colour, every time it comes back (**colour**).
  - **GRID**: the whole piece bar by bar as a chord chart - each chord where it starts in its bar, % for a bar going
    on, the motifs' colours, the bar playing outlined; a click: the player there.
- **CHORDS LIVE**: the same motifs, and **NEXT ?** - the next chord guessed from what came after the same chords before.
- **STEMS - DRUMS back**: MUTE / SOLO **DRUMS** (drums and percussion). The bass was doubled in the stems (two heads of
  the model giving the same bass): fixed, also for pieces already separated - SOLO OTHER no longer holds an inverted
  bass. RESET STEMS on a piece separated before: its drums. A good source (FLAC, WAV, a high-bitrate MP3) separates
  far better than a video's compressed sound.
- **LIGHTS**: **ADVANCE** (everything sent earlier: the light rig's delay), **INTENSITY** (a CC following the music's
  level), **FAST** only before a real rise, its **RATE** (a CC: the drummer's hits or a ramp), **CHORD COLOURS** (warm
  for major, cold for minor) with a **LEARN** window.
- **Mac**: PianoToLife > **Settings...** (Cmd+,) and **Window > Gather windows on main screen / Move windows to screen n**
  (a window opened on a screen you cannot see).

## 11.7.5

**11.7.5: CHORDS' beats follow the music; TEMPO and b / #; a LOOP's section in CHORDS and MAGIC VIEW; the .wptl no longer grows.**

- **CHORDS - the beats**: found with the kick and the bass too, the tempo followed as it moves (live, rubato), never
  doubled on a build-up. On disco and funk the grid no longer falls on the off-beats (the hi-hat): the chords change on
  the beat. Measured on 46 pieces against reference beat grids: 62 % -> 68 % of the beats within 70 ms.
- **CHORDS - TEMPO** (left of PIANO ONLY): the piece's tempo **as found**, **/2**, **x2**, **x2/3** (ternary) or **x3/2**
  - when the beats follow the eighths, the beats are found again at the tempo chosen. Kept for the piece.
- **CHORDS and MAGIC VIEW - b / #**: the chords, the key and the score's key signature **in flats** or **in sharps**
  (AUTO: the key's own way). Never flat chords over a score in sharps, nor the reverse: a key that has no key signature
  the way chosen (Dbm in flats) is written the other way (C#m). Kept for the piece, the two windows in step; the EXPORT
  follows.
- **CHORDS - diminished chords**: a minor chord without its fifth but with a diminished fifth is named dim or dim7
  (Cm -> Cdim7).
- **The LOOP's section** (CHORDS and MAGIC VIEW): **IN** and **OUT** at the nearest beat, their marks dragged freely,
  **RESET**; **LOOP** (the media player's) loops the section, with very short fades - lit after OUT, it goes back to IN
  at once. IN, OUT and RESET can be learned by a MIDI pad (right-click). Not kept: another piece clears it.
- **MAGIC VIEW**: new reading defaults (SENS: PIANO and OTHER 50 %, VOICE 100 %; VOICE: MIN NOTE 60 ms, SMOOTH 150 ms,
  DETECTION 0.15 - your own settings are kept: double-click a slider for the new default); ALL no longer stays empty
  after an analysis; the bar lines drawn before the first beat's notes; the window opens wide enough for its buttons.
- **SAMPLER**: a set saved in its own .wptl no longer keeps the samples it does not use any more (unless another set of
  its folder uses them): the .wptl no longer grows each time a microphone's samples are replaced. When it gets smaller,
  the older .wptl goes to the Trash.

## 11.7.4

**11.7.4: presets from MIDI now load; the tags of a .mov are written.**

- **Program Change, PRESET + / - and PRESET (CC) load the preset.** PianoToLife took them for "SAMPLER EDIT is open"
  even when it was not, so no preset was ever loaded from MIDI (since 11.5.2). Fixed: a button or a pad (PRESET + / -),
  a CC's value (PRESET (CC)) and a Program Change load the preset at once. Under PROGRAM CHANGE in MIDI CONTROLS, "Last
  preset asked" tells what was loaded.
- **TAGS > WRITE INTO THE FILE on a .mov**: the tags were written but not read back, so the original was kept ("the new
  file does not have the new tags"). The tags of a .mov (QuickTime) are now read: written, checked and shown.

## 11.7.3

**11.7.3: MAGIC VIEW - each part's reading settings, ALL on two staves; presets from MIDI that load for sure; LYRICS faster with a language chosen.**

- **MAGIC VIEW - each part's reading settings** (right-click PIANO, VOICE, OTHER or BASS, or click "sens."):
  **VOICE** and **BASS**: **MIN NOTE**, **SMOOTH** and **DETECTION** - lower keeps more notes (a soft or low voice: try
  DETECTION 0.20). **PIANO** and **OTHER**: **MIN NOTE**, **JOIN** (a key cut in two is one note), **ATTACK** and **HOLD**
  (more attacks, longer held notes). The defaults are the reading as before; double-click a slider to go back to it.

<p align="center">
  <img src="screenshots/Screenshot-AG.png?v=1173" alt="MAGIC VIEW ALL (11.7.3): VOICE, PIANO, OTHER and BASS as a score, and the VOICE reading settings (MIN NOTE, SMOOTH, DETECTION)" width="900">
</p>

- **ALL 2**: STAFF, ALL, then **ALL 2** - every part on one grand staff, each in its colour (the voice, the right hand and
  the upper notes above; the bass, the left hand and the lower notes below): a compact piano-vocal score, live and in
  EXPORT.
- **MIDI presets**: a CC learned in MIDI CONTROLS works from either input (the PADS / CONTROLS input or a piano input); a
  Program Change, PRESET (CC) or PRESET + / - that needs HOST or SAMPLER switches the mode first, then loads the preset
  once the piano is loaded; MIDI CONTROLS tells what happened ("Last preset asked: ... -> loaded ...").
- **LYRICS**: with a language chosen in LANG, the lyrics are written in it at once (no more "finding the language").
  AUTO and MULTI work as before.
- **E-flat minor** is written in flats in MAGIC VIEW too when the key is found from the notes (a MIDI file).

## 11.7.2

**11.7.2: MAGIC VIEW writes the score - note values, bars and chords, live and in an EXPORT (PDF, MusicXML, MIDI); presets from any CC.**

- **MAGIC VIEW, the staff in note values**: STAFF and ALL now write the notes as a score - quarters, eighths,
  sixteenths, triplets, dots, ties across the bars, beams, rests - on CHORDS' beats and bars. The **chords** are written
  above the staff in every view, and each **bar has its number**.
<p align="center">
  <img src="screenshots/Screenshot-AF.png?v=1172" alt="MAGIC VIEW ALL (11.7.2): VOICE, PIANO, OTHER and BASS written as a score - note values, bars and their numbers, the chords above" width="900">
</p>

- **The metre**: **AUTO / 4/4 / 3/4 / 6/8** (right of STAFF, kept for each piece). AUTO finds the waltzes and the 6/8 ballads
  whose bass marks the bar (a waltz without a marked bass: choose 3/4). The bars are placed over the whole piece: where
  the music shifts the bar by a beat or two for a while, the bar lines follow.
- **PIANO and OTHER read by Basic Pitch** (the note-reading model already used for VOICE and BASS): far more notes found,
  far fewer wrong ones (on a test piece: 224 of 254 notes found, 21 extra - before: 148 found, 232 extra). OTHER is read
  without the drums' hits. **SENS** reaches further (soft attacks: strings) and is kept for each part (PIANO 30 %,
  OTHER 85 %, VOICE and BASS 50 % by default).
- **ALL**: the **BASS** stem now has its own staff, under OTHER.
- **EXPORT** (MAGIC VIEW, right of PLAY): once everything is analysed, the score of what the view shows, in a folder you
  name (the piece's name by default): **.pdf** (the staves as drawn, A4, ready to print - no other program needed),
  **.musicxml** (for a score program, MuseScore for example: notes, rests, ties, key, metre, tempo, chord symbols) and
  **.mid** (it plays in time with the recording; the chords as markers). Up to the music's end.
- **MIDI CONTROLS - presets**: **PRESET (CC)** - a CC's value chooses the preset: 65, 66, 67... the 1st, 2nd, 3rd preset of
  the SAMPLER list, 63, 62, 61... of the HOST list, 64 nothing (a button sending CC 87 = 67 always loads the 3rd SAMPLER
  preset; a knob loads once it rests). **PRESET + / PRESET -** step through the list. A **Program Change** now loads the
  preset at once (no "Load preset?" window), and MIDI CONTROLS shows **the last Program Change received** (program, bank,
  channel, input) - to see at once whether your controller's Program Change arrives.

## 11.7.0

**11.7.0: the stems as a mixer - BASS, PIANO, VOICE and OTHER, each muted or alone; MAGIC VIEW reads the voice anew and now the bass; CHORDS PIANO ONLY.**

- **MUTE / SOLO** (media player): the separated piece as a small mixer - a **MUTE** row and a **SOLO** row for **BASS**,
  **PIANO**, **VOICE** and **OTHER** (in place of NO VOICE / NO PIANO / VOICE / PIANO). Mute the bass to play it yourself,
  keep the bass alone to learn its line, take the piano and the voice out to play with the band... Several SOLO are heard
  together; while a SOLO is lit, the MUTE row does not count. CLEAN PIANO and the singers' buttons work as before. All
  parts on: the recording itself, to the sample.

<p align="center">
  <img src="screenshots/Screenshot-AE.png?v=1170" alt="The media player (11.7.0): the stems as a mixer - MUTE and SOLO for BASS, PIANO, VOICE and OTHER, MAGIC VIEW beside them" width="900">
</p>

- **The bass separated**: the separation now gives the **bass** (bass guitar, double bass, synth bass) besides the piano
  and the voice - and it is **faster** (about 13 %: 141 s instead of 163 s for a 4 min 39 piece, measured on a Mac). OTHER =
  everything else (drums, guitars, strings...). Stems separated before 11.7 keep working, without BASS (greyed): RESET
  STEMS separates the piece again, with it.
- **MAGIC VIEW VOICE, read anew**: the sung line is now found by a note-reading model (Basic Pitch, Spotify, Apache 2.0),
  each note's pitch measured on its steady part - far fewer stray notes than before (vibrato, slides, breaths).
- **MAGIC VIEW BASS**: PIANO, VOICE, **BASS**, OTHER - the bass line read the same way, set for a bass (short notes of a
  walking bass, the right octave), on the keyboard and on the staff, written an octave up with an "8" under the bass clef
  as bass parts are (two for a very low synth bass); in ALL, the bass staff comes from the bass itself.
- **The stems are used as soon as they are ready** (on the disk or in memory), whatever the player plays: CHORDS (NO
  VOICE) and MAGIC VIEW read them at once, without a click in the player.
- **CHORDS PIANO ONLY** (beside NO VOICE): the chords read on the piano alone - for a piano and voice duo, a live with
  applause, a piece whose other instruments blur the harmony.
- **CHORDS LIVE**: **LISTEN DELAY** (0 to 10 s): if what you hear is delayed on purpose (a virtual cable with a delay),
  choose the same delay. The **A4 heard** now tunes the analysis (a band playing at 442 Hz is read in tune).
- **FOLDERS**: **PLAYED**, **STEMS READY** and **DUPLICATES** each in two, **AUDIO** and **VIDEO**.
- **MIDI CONTROLS**: **MIC 1-5: MUTE** (the M of SAMPLER MIX: instant, the samples stay loaded - MIC on / off unloads and
  loads them); **PROGRAM CHANGE** also from the PADS / CONTROLS input; Bank Select (CC 0) **1 = HOST, 2 = SAMPLER, 0 or none
  = the mode shown** (keyboards send Bank 0 before each program: it used to switch to HOST).
- **Fixes**: a piece whose tags were changed finds its stems again; TAGS > WRITE INTO THE FILE checks the lengths with
  FFmpeg (an AV1 video said "length differs"); LYRICS with a language chosen no longer lingers on "finding the language".

## 11.6.0

**11.6.0: CHORDS LIVE - the chords of what you hear, as it is played; CHORDS without the voice, with the mouse, and written as musicians write them; LIGHTS FAST, a strobe on the transitions.**

- **CHORDS LIVE** (right-click on CHORDS): the chords of an **audio input or a microphone** (a band, a singer, another
  instrument, a record) or of **one application's sound** (APP: a browser, a music player - macOS 14.2 or later, Windows 10
  version 2004 or later), as they are played. The chord now in big letters with its **degree** (I, IV, V7, vi, bVII...),
  the **key** - steady, it changes only on a real modulation - with the **scales to improvise** on, and the **A4 heard**.
  Every chord since ON is laid out as a **chart**, each with its degree; a sequence that **comes again** (a verse, a
  chorus, a loop of 4 chords) takes **the same colour** each time, marked "x2", "x3"; the bottom line counts the piece's
  chords. **CLEAR** before a new piece. A chord is shown once it has been heard clearly, so it always comes a little
  after it is played (about 0.6-0.8 s): enough to follow a song and find your way in it, not to land exactly on a chord
  change. The input is **only listened to**: never played back, recorded nor bounced. LIGHTS (SEND CHORDS) sends its
  chords while the media player is not playing. macOS asks once for the microphone, or for "System Audio Recording" (APP).

<p align="center">
  <img src="screenshots/Screenshot-AC.png?v=1160" alt="CHORDS LIVE (11.6.0): the sound of an application, the chord now and its degree, the key and its scales, every chord as a chart, a sequence that comes again in its own colour" width="620">
</p>

- **CHORDS NO VOICE**: when the piece's stems are already there, CHORDS can read the chords **without the voice** (piano +
  the rest): a sung note is no longer heard as the chord's. Off by default (beside AUTO | BEATS | FREE); never a separation
  started for it; without stems, the mix as before; stems ready later: analysed again.

<p align="center">
  <img src="screenshots/Screenshot-AD.png?v=1160" alt="CHORDS (11.6.0): NO VOICE beside AUTO | BEATS | FREE, the chords read without the voice (stems)" width="620">
</p>

- **Better chords**: a dominant is read major when its major third is heard (C# before F#m, not C#m), and the V of a
  II-V-I is major even when its third is not heard (Cm - F - Bbm, not Fm).
- **The chords written as musicians write them**: sharps or flats by the key (F#m in A, Bb in F), the root by its degree
  (Bb in G, G# in A minor), the bass as a note of the chord (E/G#, D/F#, B7/D#); never Cb, Fb, E# nor B# (B, E, F, C),
  E-flat minor rather than D-sharp minor. In CHORDS (each passage by its local key), after TRANSPOSE, in CHORDS LIVE.
- **Scratch the chords' lane** (CHORDS): hold and pull it - the piece follows the mouse with its sound, like a record
  (slow, fast, backwards; silent when still), the exact time shown; released, the player is there. A click on a chord:
  the player at its start.
- **LIGHTS FAST** (right-click on LIGHTS): a strobe on the **transitions into a new part** - from the fill (or 2 beats
  before) to the new part's first beat, at least 4 bars apart, found from CHORDS' attacks and the rise of the level; its
  **SENSITIVITY** 1-10 and the passages in orange on the media player's bar. FAST's note (40, E1) goes to its own port,
  **FAST OUT** ("PianoToLife Strobe" on a Mac): map your strobe there (set it to PRESS in the lights program; **TEST**
  sends the note for 1 s), the clock stays on LIGHTS' port. The strobe is turned off at each piece, at its end, at a
  pause or a jump. A pad can switch FAST on / off.
- **Windows**: STEMS and LYRICS now work with any file name (a character Windows cannot pass to the separation or Whisper
  engine - a "⧸" in a YouTube title - made them fail); an MKV / WebM video, or one in VP9 / AV1, is read through FFmpeg
  only (Windows' own reader could hang on them), and PianoToLife says so when FFmpeg is missing.
- **FFmpeg** (optional, for MKV, WebM, Opus...): install it once - Mac `brew install ffmpeg`, Windows
  `winget install Gyan.FFmpeg` (in a Terminal) - then restart PianoToLife: it is found by itself.

## 11.5.2

**11.5.2: MIDI CONTROLS - your controller's knobs, faders and pads on PianoToLife's settings; lyrics that keep what Whisper heard well.**

- **The MIX keeps a sung passage the LRC lacks**: an intro, a verse, sung but missing from the LRCLIB lyrics (the
  spoken-sung opening verse of a 1962 version of "Les feuilles mortes", for one) was left out of the MIX - it took only
  2 to 8 words heard that the LRC did not have. A longer passage is now added as lines of its own, with the times heard,
  when Whisper was sure of it on the whole (90 %) and it is not one phrase said again and again; lit in blue - a click
  takes it out.
- **"% of the song" beside "% heard"**: each LRCLIB result said only the share of its own words the voice sings - 99 %
  for lyrics without the intro, as every word they have is sung. It now also says the share of what is sung that the
  result has ("99 % heard, 70 % of the song"): a missing intro or verse shows at once.
- **SAVE SAMPLES says when the disk is too small** (GitHub #25): before writing anything, PianoToLife now compares the
  room the save needs (the new .wptl is written beside the old one, plus the work copies to encode) with the free space on
  that disk, and says it in a window ("about 6.2 GB needed, 2.1 GB free") - nothing is started. A save that fails anyway
  (a disk filled meanwhile, a read-only folder, a sample missing) is said in a window too, no longer only on the status
  line where the progress bar had just gone: the old .wptl is untouched, nothing is lost.
- **TRANSPOSE back to 0 at each piece** and at each start of PianoToLife, as SPEED: it is for the listening, when you
  need it - no longer remembered for each piece.
- **MIDI CONTROLS** (GitHub #24): a knob, a fader or a button of your MIDI controller can now move VELOCITY CURVE,
  DYN RANGE, Resonance Level, VOL, BODY, SYMPATHETIC RESONANCE on / off, PIANO COMP, REVERB and ECHO (on / off and every
  knob), EQ1 / EQ2 on / off and MIC 1-5 on / off (SAMPLER MIX). Click **MIDI CONTROLS** (KEYBOARD, beside MIDI Monitor),
  LEARN, then move the control (the window says what it receives). The keys, the pedals (CC 64, 66, 67) and Bank Select
  always go to the piano; what is learned keeps its channel and no longer reaches the piano nor the recording. A switch
  can also learn a pad's note: from a controller of its own, chosen as **PADS / CONTROLS input** (the same as PADS - untick
  it among the piano's inputs), or, on a keyboard with pads, on another channel than the keys (often 10). A switch:
  TOGGLE (each press switches it - a pad) or LATCH (on while pressed or latched). One button, one thing: a button already
  used by the MIDI player (PLAY, REC...), the media player, LIGHTS or PADS is refused and the window says where - and the
  other way round; the window lists everything learned elsewhere. Kept for your controller, whatever the preset. In a DAW
  the controls move while PianoToLife's window is open.

<p align="center">
  <img src="screenshots/Screenshot-AB.png?v=1152" alt="MIDI CONTROLS (11.5.2): PADS / CONTROLS input, PROGRAM CHANGE, LEARN / FORGET / TOGGLE for each control, what LEARN received, the buttons learned elsewhere" width="520">
</p>

- **Program Change to the presets** (optional, in MIDI CONTROLS - off by default: they still go to the hosted piano): Bank
  Select (CC 0) 0 = HOST, 1 = SAMPLER, and program n = the n-th preset of that list. A SAMPLER preset loads its samples
  first: a few seconds.

## 11.5.0

**11.5.0: MAGIC VIEW you can move around in, and a cleaner sung line.**

- **Drag to move**: drag the staff left or right, or the falling notes up or down, to bring any moment under the
  playhead; let go, and the player goes there (the media player, or the MIDI player - stopped, it plays from there, as
  GO TO BAR). The hand cursor shows where you can drag.
- **The playhead in the middle of the staff**: the notes just played on the left, the ones coming on the right.
- **PLAY / PAUSE in MAGIC VIEW (Media)**: the media player's own button, the same state in both windows - pause, drag to
  the note you want to check, play again.
- **The sung line without its slides** (VOICE): a singer slides from one note to the next, attacks a note from a
  semitone under or over it and lets it fall at the end of a phrase - those were read as short wrong notes (a D# between E
  and D, an F before an F#). They are no longer shown: a note under 150 ms a semitone from the note it touches.
- **The sung line read better**: a wide vibrato (a semitone each way) is one held note, no longer
  A-G#-A-G#; a hoarse voice whose reading jumped to the octave from one moment to the next stays at its octave; the
  room's echo after a phrase (20 dB under the voice) is no longer read as notes; a hoarse voice's octave, read for a
  while in place of the voice, is put back; a voice between two semitones takes the one in the key or in the chord
  sounding (CHORDS) - a note sung in tune never moves.
- **STAFF > ALL** (Media): click STAFF again for ALL - a song sheet: CHORDS' chords on top (the one sounding in red),
  the VOICE (written an octave up for a low voice), the PIANO on its grand staff (HANDS) - only when the piece has a
  piano -, and OTHER on a grand staff (the bass in amber, the other instruments in blue); one key, the bar lines across,
  the same playhead and the same drag. The keyboard stays and lights every part. Each part is written where it needs the
  fewest ledger lines (a low voice an octave up, the "8" under the clef, as in a song book), each staff has the room its
  own notes need, and the chords are spelled as the key (F#m and C#7/E# in A, not Gbm and Db7/F).
- **CHORDS: a major chord sliding to its minor (D -> Dm), or the reverse, is no longer read as one chord**: the key's
  prior used to take both to the chord of the scale (Dm for the whole passage in A minor). The change is kept when each
  part's own third is clearly heard and lasts at least a second. Measured on 40 pieces: one other piece changes - a
  classic IV -> iv (Bb -> Bbm).
- **ECHO** (to play Robert Miles or electro): click **ECHO** beside EQ, under REVERB - the echo takes the place
  of COMP / REVERB, as the EQ does (click again to come back; a dot on ECHO when it is on). TIME in ms, or on the tempo
  (1/2, 1/4, **1/8 dotted** - the "Children" sound -, 1/8, triplets, 1/16): the host's tempo in a DAW, else the MIDI file
  playing, the piece playing (CHORDS' BPM, with SPEED) or the metronome's. FEEDBACK (the repeats), LEVEL (the repeats'
  level - the piano itself stays), TONE (each repeat darker, as a tape echo), LOW CUT (no bass in the repeats),
  PING-PONG (left, right, left...). After COMP and before REVERB: the repeats in the same room as the piano. Saved with
  the preset and the session, in BOUNCE too; 32-bit float, no click when TIME or the tempo changes while it plays.

<p align="center">
  <img src="screenshots/Screenshot-Y.png?v=1150" alt="ECHO drawer (11.5.0): ECHO, DEFAULT, 1/8 dotted, PING-PONG, 375 ms - 120.0 BPM (MIDI file); TIME, FEEDBACK, LEVEL, TONE, LOW CUT" width="560">
</p>

- **SAMPLER EDIT: IMPORT...** (top row, beside NEW): choose a folder of samples (or samples, an .sfz, a .dspreset) - the
  same as dropping it, without dragging files across windows. From a folder only the samples are taken: notes, scripts
  and other files are left out.

<p align="center">
  <img src="screenshots/Screenshot-AA.png?v=1150" alt="SAMPLER EDIT (11.5.0): IMPORT... beside NEW, and DRY / DENOISE / BODY with PIANO PLAYS ORIG. / V1 / V2 / V3" width="760">
</p>

- **The main window says what the password is for**: "MEDIA password (29 USD/EUR): pianotolife@outlook.com" (it read
  "Options password"), and "Support PianoToLife" opens PayPal or Buy Me a Coffee - both are fine.
- **SPEED back to 100 %** at each piece and at each start of PianoToLife (it was remembered for each piece).
- **The notes read against the recording's own tuning, the one TUNING shows** ("Recorded at A4 = ..."), measured on the
  whole recording - no longer on the separated voice alone, where a singer sliding and singing a little sharp could
  tip a note onto the next semitone. MAGIC VIEW, CHORDS and the pitch correction share one reference.

- **VIDEO and KARAOKE by right-click**: a
  right-click on **VIDEO** in the player turns its full screen on or off (and opens it, in a window or in full screen,
  when it is closed); a right-click on **KARAOKE** gives all the karaoke display options - LYRICS, FOR LIVE, COVER,
  SPLIT, BALL, SCROLL, COLOUR, Size, Text, Band, Offset - set on VIDEO at once, wherever it is; remembered when VIDEO
  is closed.

<p align="center">
  <img src="screenshots/Screenshot-Z.png?v=1150" alt="KARAOKE (right-click, 11.5.0): LYRICS, FOR LIVE, COVER, SPLIT, BALL, SCROLL, COLOUR, Size, Text, Band, Offset, Karaoke on its own screen" width="420">
</p>

- **The karaoke on its own screen**: with two screens or
  more beside PianoToLife's, KARAOKE's right-click > **Karaoke on its own screen** puts the lyrics in a window of their
  own, full screen on the screen chosen (on black, or on the cover), and VIDEO shows the picture alone. Remembered:
  opening VIDEO brings it back on that screen (if that screen is not there, the lyrics are back in VIDEO). "With the
  video (one window)", or closing the karaoke window, puts the lyrics back in VIDEO.
- **EDIT LYRICS: WHISPER / LRC / MIX**: the list above the text now offers WHISPER (the
  words heard, as lines), each LRCLIB result as it is (LRC), and its **MIX**: the LRC checked word by word on what
  Whisper heard. Where they differ, the word is lit - orange: the LRC's kept, blue: Whisper's - and a click on it takes
  the other one. Measured on 250 pieces: where the two differ, even with Whisper sure of itself, the LRC is right most
  of the time ("reboire" / "revoir", "homme" / "nom"), so the LRC's word is the one kept; the words you corrected
  win. With the voice heard, the window opens on the MIX of the best result (no longer on the LRC alone: SAVE took
  it).
- **Correct the words heard in the WHISPER column**: double-click a word to type it again (several words share its
  time; empty: deleted); right-click: correct, delete, add a word after it. Corrected words turn green and are saved
  with the piece (a new LYRICS analysis starts again from Whisper); WHISPER and MIX use them at once. Words Whisper
  was unsure of (under 60 %) are shown in amber.
- **Whisper's loops taken out**: Whisper
  sometimes writes a refrain again and again, its words piled up at one instant (122 of 672 analyses). Piled words that
  repeat what was just heard are taken out; real words whose times collapsed are spread until the next word; a phrase
  said 3 times or more in a row, squeezed, keeps its first copy; a long phrase said 7 times or more in a row (any
  phrase 10 times or more) keeps its first copy too. In a piece heard in two languages, a passage that loops no longer
  wins over the other language's (a loop always looks sure of itself). Done as the words are read: nothing to analyse
  again. And at the source: Whisper now hears each 30-second window on its own, without reading again what it
  wrote before (what made it loop) - for the pieces analysed from now on (DELETE LYRICS, then ANALYSE, for one already
  analysed).
  Lyrics already saved with lines piled up (3 or more within a quarter of a second) are spread as they load. The BALL
  now follows only the words heard that are the line's own words (the others between them).

## 11.4.8

**11.4.8: the sampler engine and every audio process with the best sample-rate conversion, in 32-bit floating point.**

- **BOUNCE at the rate you choose**: the BOUNCE options get a **Samplerate** - *44.1 kHz (CD)*, the default, or *as played*
  (the rate PianoToLife plays at, 48 kHz for instance: nothing converted, for a video). From 48 kHz to 44.1 kHz the
  conversion is clean: on the Mac, **Core Audio**'s own converter at its highest quality (Mastering, the one good Mac audio
  software relies on); on Windows, **PianoToLife's own windowed-sinc converter** (flat to 20 kHz, aliasing below -120 dB)
  - nothing to install. Measured on a PC: a bounce at 48 kHz and the same at 44.1 kHz stay within 0.2 dB up to 20.5 kHz,
  with the same length.

<p align="center">
  <img src="screenshots/Screenshot-X.png?v=1148" alt="BOUNCE options (11.4.8): Format, Resolution, Samplerate - as played (48 kHz, no conversion) or 44.1 kHz (CD) - Speed, Normalise, LUFS ceiling" width="340">
</p>

- **The best sample-rate conversion everywhere**:
  - **the sampler's voices**: a key played at another pitch than its sample (FIX KEYS, a temperament, A4 other than 440, a
    sound card at 48 kHz...) is now read through a **32-point windowed sinc** instead of a linear interpolation: the treble
    stays clear and clean (error below -95 dB up to 15 kHz, where the linear one was at -15 dB at 10 kHz). A key played at
    its own pitch and rate is copied exactly, at no cost;
  - **the media player, its stems and the pads**: one real-time sinc converter from the file's rate (and the SPEED) to the
    sound card's (flat to 20 kHz, aliasing at -112 dB), instead of two linear ones; a file at the card's rate and normal
    speed plays bit-exact. The BOUNCE with the media's audio uses it too;
  - **the separation into stems, the reverb's IRs and the lyrics' speech recognition**: their input goes through the same
    clean converter as the BOUNCE (it was linear).
  - All of the audio is processed in **32-bit floating point** (the converters add up in 64 bits); the final files are 16
    or 24 bits with a TPDF dither.
- **DYN RANGE** (SAMPLER, above the velocity curve): how much louder v127 is than v1 over the whole keyboard, in dB,
  starting from the reference that AUTO DYN measured ("40.3 dB (ref Grand B)") - less for a gentler piano, more for a wider
  one, down to 0 dB (flat). A double-click or **DEFAULT** brings back the reference. Kept with the instrument.
- **CAL hidden in SAMPLER**: AUTO DYN already calibrates the sampler's dynamics, and the CAL curve (Even / Grand D / Grand B
  / Upright) was adding a second correction on top of it. CAL stays in HOST.

## 11.4.7

11.4.7 brings together everything of 11.4.5 and 11.4.6 (withdrawn: a MIDI pad learned could silence keys of the
piano), with that fixed and a better search.

**11.4.7: every key plays - a MIDI pad never takes a note of the piano.**

- **Fix**: a MIDI pad learned for LIGHTS or a media player's button took its note from every MIDI input: when that note
  was a key of the keyboard (F1, F#1, G1...), the key no longer played the piano. A pad now keeps its source - the
  controller chosen in PADS, or a MIDI input's channel - and only that source is taken: the keys of the keyboard that
  plays the piano always play it. Pads learned in 11.4.5 / 11.4.6 answer only from the PADS controller (learn again for
  another input). A LEARN of a key of the keyboard is told ("Forget it" / "Keep it"), and the MIDI PAD menus show the
  source of each pad ("note F1 (PADS controller)", "(ch 10)").
- **The media player's search**: the small words are optional - "d'amour et d'amitié" finds "D'amour ou d'amitié". The
  pieces with every word come first, then those that only miss a small word (et, ou, de, la, the, and...).

## 11.4.6 (withdrawn - everything in 11.4.7)

**Your Piano Model now lives in your preset - and the whole piano is one file.**

- **The Piano Model is part of the preset** (HOST and SAMPLER): capture, and PianoToLife offers to keep the new model
  in the preset or instrument playing - one click on **SAVE**, and that's all. No file to name, nothing to keep, nothing
  to load again: the model comes back every time the preset is opened, on this computer or on another one (copy the
  preset, the model goes with it), even if its `.srpiano` file is deleted. No more piano playing another piano's model.
  - The capture takes the name of the preset or instrument and its version ("MY-PIANO V1"): **no name to type**.
  - The offer comes once the capture's AUTO CALs are done (or put off): SAVE keeps the model **and** its calibration.
  - In SAMPLER, **each version (ORIG., V1, V2, V3) keeps its own model**: change the version, the model follows. The
    versions menu shows the model of each.
  - **EXPORT SR** (new, under Load SR) writes the model playing to a `.srpiano` file, to keep or share it; **Load SR**
    still loads one into the piano playing (SAVE keeps it there).
- **One .wptl for the whole piano** (SAMPLER): the versions V1 / V2 / V3 (MAKE, MERGE MICS) are written inside the
  piano's own `.wptl`, beside its original samples - no more `-dry.wptl`, `-dry2`, `-dry3` beside it. A version can no
  longer stay tied to the samples of the piano it was saved from. The original samples are never touched, and a stop
  in the middle leaves the piano as it was.
- **Your pianos with versions in separate files**: when one is opened, PianoToLife asks once to put them in ("One file
  for the whole piano"): the samples are copied as they are (same sound), in the background, and the piano's own older
  files go to the Trash.
- **Tidied by itself**: a version made again or deleted leaves unused room in the `.wptl`; once a quarter of the file is
  unused, it is written again on its own (when the disk has room for it).
- **Where the samples are**: hover the version badge (ORIG. / V1...) or open its menu: "Samples: MY-PIANO.wptl (ORIG. +
  V1 + V2, 0.9 GB)".
- **SAVE of a version without a window**: an instrument saved from another one could keep asking for a new name ("an
  instrument of other samples") at each SAVE of a version. A version now follows its instrument's samples, and SAVE
  writes the version playing.
- **Deleted instruments no longer come back**: opening an old copy of an instrument (in a sub-folder of the library,
  its samples elsewhere) wrote it again beside its samples. Nothing is written when an instrument is opened any more
  (SAVE writes it), and the list shows only the instruments that play where they are (their `.wptl` beside them).
- **Fixes**: wrong characters in the capture's progress lines ("analysing real peaks"); Whisper's filter of fake lyrics
  now recognises its French words with accents ("Sous-titres réalisés par la communauté d'Amara.org"...).

## 11.4.5 (withdrawn - everything in 11.4.7)

**LIGHTS: your show's lights in time with the music - its tempo, its bars and even its chord changes.**

- **LIGHTS** (new): the piece playing drives a lights program (DMX software such as SoundSwitch) by MIDI. **The clock**
  (MIDI clock, Start / Stop): its loops and effects follow the piece's tempo. **BEAT**: a note at each beat (36; 37 on
  a bar's first beat). **CHORDS**: a note at each chord change, 48 + its root (C3 = C ... B3 = B) - give each root its
  own scene: the lights change with the harmony, not only with the beat. **DIVIDE 1 · /2 · /4**: every beat or chord,
  or every 2nd or 4th - the clock too (/2: the lights at half the tempo, for a verse; 1 for the chorus). The beats: the
  MIDI file's bars (MIDI player) or CHORDS' grid (media player, analysed by itself). A **LIGHTS** button in the MIDI
  player's bar (beside METRO) and in the media player's top row (beside CHORDS): click on / off; right-click: OUT,
  SEND (BEAT / CHORDS / BOTH), DIVIDE, MIDI PAD / CONTROLLER. Only what LIGHTS makes is sent - never what you play.
  - **Mac**: PianoToLife makes its own MIDI port, **"PianoToLife Lights"**, at launch - choose it in the lights program
    (SoundSwitch: MIDI Sync In). Nothing to install. It stays open: LIGHTS off only stops sending.
  - **Windows**: a loopback MIDI port is needed between the two programs (loopMIDI, or Windows 11's own loopback
    ports), or a MIDI port of the lights program itself: choose it in OUT (right-click on LIGHTS).
- **A pad for each LIGHTS action** (right-click on LIGHTS > MIDI PAD / CONTROLLER): LIGHTS ON / OFF, DIVIDE 1 / 2 / 4,
  SEND BEAT / CHORDS / BOTH - LEARN, hit the pad. A pad's DIVIDE changes on the next beat: the lights stay in time.
- **The media player's buttons by a pad**: right-click on PLAY, STOP, previous, next, LOOP, NO VOICE, NO PIANO, VOICE,
  PIANO > MIDI PAD LEARN. The pad's note is taken away (never played on the piano nor recorded). Works with the
  controller chosen in PADS, or one enabled in the MIDI settings.
- **A show in a few minutes** (example: SoundSwitch): take "PianoToLife Lights" as its MIDI sync input; SEND BOTH; map
  notes 48-59 to scenes or loops; a pad for /2 or /4 in the verses and one for 1 in the choruses.
- **MERGE MICS: the level of the merge**: the window says how loud the merge is against the first microphone alone
  (measured as MERGE mixes, again at each change of the MIX; orange above +6 dB), and **MATCH** lowers every microphone
  heard in the MIX by that amount, their proportions kept. MERGE still merges exactly what the MIX plays. The rule:
  the same sample on 2 / 3 / 4 / 5 microphones adds +6 / +9.5 / +12 / +14 dB; real, different microphones about
  +3 / +5 / +6 / +7 dB. Nothing ever clips (one common headroom, given back when played).
- **"Sampler: 2816 samples (1408 heard)"**: the main window also says how many samples the MIX plays (a merge into a
  version keeps the other microphones' samples, switched off).
- **Lyrics in the language sung**: with a language chosen (LANG: EN...), a piece sung in another one came out
  translated. The voice's language is now checked first; clearly another one: written in it, and said.
- **LRCLIB's lyrics checked on the voice by themselves**: taken while the piece was still being separated, their
  times could not be checked (another version: a minute off). Now said in orange ("NOT checked on the voice yet -
  separating 86 %"), and as soon as the voice is there they are timed on it, their text kept. LYRICS EDIT shows the
  analysis' and the separation's progress on its status line.
- **Fix (in live)**: the pieces' column of the media player could be late on the playlist (a file added and another
  removed): a click played the neighbour of the piece shown. The column now follows every change, and a click always
  plays the piece it shows.

## 11.4.4

**Several microphones played as one, hollow notes put back in phase, and a VOICE that follows the singer.**

- **MERGE MICS** (SAMPLER EDIT, second row, new): the microphones heard in the MIX mixed exactly as the MIX plays them
  (level, PowerPan, WIDE, delay, each from its own start) into **one stereo sample per strike**, played alone: one voice
  per note (half the polyphony and the disk of two microphones), and nothing can drift between microphones any more.
  **Into a free microphone** of the set (the merged samples become MIC n, the others are switched off in the MIX to
  compare) or **into a version V1-V3** (the original stays as ORIG.). Its window stays open beside the MIX and follows it
  live: each microphone's state, the share of each one, the strikes merged. **OPEN MIX** is always there; with fewer than
  two microphones heard, **SWITCH ON ALL** switches every microphone with samples on. When the microphones' layers differ,
  each strike is merged with the layer that plays at its velocity (as the MIX does), and the window suggests **SAME
  LAYERS** first (orange) for the most faithful merge.
- **SWAP MICS**: right-click on a MIC button of SAMPLER EDIT to swap two microphones (their samples, versions and MIX
  settings).
- **PHASE FIX** (DRY panel, new option of MAKE): a sample whose left and right channels are offset in time far more than
  its neighbouring keys' (a spaced pair of microphones, a note recorded apart) loses its fundamental when the two channels
  meet - in mono, in a narrow MIX, in the room: **a hollow note**. MAKE measures every sample of every microphone in the
  lows, compares it with the keys around it and re-aligns **the lows of the hollow ones only** (below 300-500 Hz): the
  highs, and so the stereo image, stay as recorded. A note that gains less than 1 dB, or whose sound is diffuse (the
  room), is left as it is. On a three-microphone grand: about 20 hollow notes, up to -15 dB in mono, back to about
  -0.5 dB. Hover PHASE FIX to read, microphone by microphone, the keys it re-aligned. For the phase alone: DRY 0 %,
  DENOISE 0 %.
- **The versions are named V1 / V2 / V3** (were DRY 1-3): a version can now be merged, phase-fixed or denoised only.
  Hover a version to read what it holds. The files on the disk keep their names: every piano opens as before.
- **MAGIC VIEW - VOICE**: the sung line, one note at a time, read as a pitch (no more notes of the voice's harmonics, of
  its breaths or of the instruments left in the stem). Silent during the instrumental parts; an octave too high on a
  voice whose second harmonic is stronger than its fundamental is folded back. **sens. - / +** now sets the quietest
  phrase shown.
- **NEED NEW SR - USE IT FOR THIS SET**: a set renamed or saved under another name asked for a new Piano Model capture
  although nothing had changed; when only the set's name differs, USE IT FOR THIS SET keeps the capture.
- **MIX in SAMPLER EDIT** opens the MIX window when switched on.
- **Tooltips** in the DRY, LISTEN, TEMPERAMENT, UNA CORDA, METRONOME and playlist search panels (they never showed one).

## 11.4.3

**A piano evened out key by key - KEY ATTACK, KEY COLOR, SAME LAYERS - and an editor where every tool can be compared on / off.**

- **SAME LAYERS** (SAMPLER EDIT, new): with AUTO LAYERS each microphone was placed on its own measures - a room
  microphone hears another level and timbre than the close one, so at one velocity MIC 1 could play one strike and
  MIC 2 another one (or a stray sample): two different strikes never sound in phase, whatever ALIGN ATTACKS does.
  SAME LAYERS gives every other microphone exactly the velocity ranges of the reference microphone you choose (the
  closest to the piano), sample by sample, paired by their **file names** (else by their order on the key). The samples
  with no counterpart on the reference microphone - an extra strike, a sample of another key, a leftover key-off - are
  listed at the end: **REMOVE THEM** or **KEEP THEM**. One UNDO step. Do it **before ALIGN ATTACKS TOGETHER**.
- **KEY COLOR** (SAMPLER EDIT, new, before AUTO COLOR): evens the hammers from key to key. The brightness of every strike
  is measured, each key compared with its neighbours at the same velocity on every microphone; a key brighter or darker
  than its neighbours on most of its layers is evened (high shelves at 2 and 4 kHz, at most 6 dB, no CPU added), a
  sample odd on its own is left, and the natural slope of the piano stays. You choose the **reference key** (C3..C5): it
  keeps its colour and the whole piano follows it. Strength 25-100 %; the files are not changed. **Lit = heard**: a click
  turns it off with its values kept (a quick A / B), another click offers TURN IT ON / MEASURE AGAIN / TAKE IT OFF.
- **KEY ATTACK** (SAMPLER EDIT, new, before KEY COLOR): evens the strikes from key to key - a hammer that hits harder or
  softer than its neighbours on most of its layers. How much each strike stands out (the peak of its first 5 ms against
  the next 45 ms) is measured; the key's first 5 ms after the strike are raised or lowered (at most 6 dB, on each
  microphone at its own strike). The same reference key, strength, lit / off switch and window as KEY COLOR. It evens the
  strike, not the hammer's timing.
- **AUTO COLOR and AUTO GAIN lit = heard** (as ALIGN ATTACKS, KEY ATTACK and KEY COLOR): a click turns them off with their
  settings kept, to compare at once; clicked off, TURN IT ON or set them again (AUTO GAIN: also TAKE IT OFF). AUTO GAIN is
  now kept apart from each key's own Gain (a set balanced before 11.4.3 keeps it in Gain until AUTO GAIN is run again).
- **The tools of SAMPLER EDIT, in the order to use them**: FILL GAPS > ALIGN ATTACKS > AUTO DYN1 / DYN2 > FIX STEPS >
  KEY ATTACK > KEY COLOR > AUTO COLOR > **AUTO GAIN** (was BALANCE) > **AUTO PAN** (the AUTO of Pan for every key; lit = heard, off = every key at the centre) > AUTO
  RELEASE > **SAME LAYERS** (last: every microphone takes the reference microphone's layers; a set aligned TOGETHER is
  aligned again on it). The row runs under the right panel too.
- **The layers of ORIG. / DRY 1-3**: each version keeps its own settings. After a SAVE, the other versions whose layers
  differ (which samples, keys, velocity ranges, starts) are listed, none ticked: COPY THE LAYERS gives the ticked ones the
  layers just saved, their own sound settings (gain, KEY ATTACK, KEY COLOR...) kept. A version set otherwise on purpose:
  leave it unticked.
- **FIX STEPS fixed**: each click moved the boundaries again, until the layers had the same width; now only the
  boundaries at 2 dB or more move, a move is kept only if the step gets smaller, and a second click changes nothing.
- **SAMPLER EDIT is wider** (1440 instead of 1280): room for the tools' row; the messages have their own line again, and
  KEY ATTACK / KEY COLOR / AUTO / AUTO COLOR / AUTO GAIN say "processing..." while they work. **PLAYS** (ORIG. / DRY 1-3) at
  the top of the key's panel, the versions not made greyed.
- **DRY versions kept after a SAVE under another name**: a piano saved under a new name lost its DRY versions ("not
  made") although they were still on the disk. They are found again (the set names them, and their key is checked);
  MAKE and delete only touch the new piano's own DRY files.
- **Changing microphone in SAMPLER EDIT loads nothing again**: before SAVE SAMPLES, each change of microphone read
  every sample's beginning again. Every microphone with samples now stays in memory while you edit; if that would take
  more than half of the computer's memory, PianoToLife asks first (KEEP THEM ALL / LOAD EACH WHEN CHOSEN).
- **Import options by default**: entering SAMPLER EDIT or changing microphone leaves only **AUTO NAME** ticked (AUTO KEY
  and AUTO LAYERS off); NEW and CLEAR ALL also tick FLAC.
- **The key read from the file names, safer**: a name ending with a code such as *Grand_C6_v127_B8OP* was read as
  B8 (the last note-like letters won), and the sample landed on the key under the drop. PianoToLife now finds, over the
  whole drop, the part of the names that is the key (*C6*) and reads that one. Checked on 11 211 samples of 7 libraries:
  no other key changed.
- **Mac**: the main window's "-" minimises the main window only (the MEDIA player and the other windows stay - 11.4.2
  could hide them all).
- **Fix (Windows)**: a piece whose name has accents could appear twice in the pieces' list after the folder was read
  again.

## 11.4.2

**A fix for two computers sharing a stems folder, and three clearer messages.**

- **STEMS READY and the green / blue dots between a Mac and a PC** (fix of 11.4.1): the stems index no longer keeps a
  path. It keeps each piece's **file name and tags** (artist, title), and each computer finds the piece in its own
  folders - the same name, or the same artist and title if it was renamed; accents compared however they are written.
  11.4.1 kept the path of the computer that made the stems (a PC's *A:\...* never matched on the Mac). After updating,
  run **FOLDERS > Reanalyse the stems index** once on each computer.
- **Samples in opposite polarity** at import (left and right cancel each other, "side only"): they were placed nowhere;
  they are now analysed on their left channel and a window says so - **KEEP THEM** or **LEAVE THEM OUT**.
- **Resonance Level very low** (-20 dB or less) when you capture the model or run AUTO CAL of the resonance: said, with
  0 dB offered (a level left at -30 dB made the resonance seem not to work).
- **The folder shown follows the disk**: files added or deleted in the Finder / Explorer appear or disappear from the
  pieces' list by themselves within a few seconds (the piece playing untouched); DUPLICATES and STEMS READY follow.
- **ALIGN ATTACKS** is **lit** when the attacks are aligned (a click puts the samples' own attacks back); the label
  "ORIG. ATTACKS" was read as the current state.

## 11.4.1

**MIDI files read bar by bar, a media player that tidies itself, and microphones aligned the way the library recorded them.**

- **MAGIC VIEW (MIDI)**: a line and a number at each **bar** (the beats fainter), **BAR n : b**, the **time signature and
  tempo** where it plays (from the file), **GO TO BAR** (a number, Enter: it plays from there, the pedals as the file has
  them), **PLAY / PAUSE** and **STOP**, and the time. Handy to find a passage, then fix it in your DAW. The main window
  shows BAR n : b too, on the MIDI player's line (now under its buttons in the wide view).
- **BOUNCE with the media's audio** ends at the **MIDI's end** (a take: the moment of its STOP), the audio faded out over
  3 s - or, as an option, at the end of the audio file.
- **ALIGN ATTACKS** with several microphones asks how: **EACH ON ITS OWN** (default, as before: each microphone on its own
  strike) or **TOGETHER** (the strike measured on the microphone you choose - the closest to the piano is advised -, every
  microphone of the layer moved by the same amount: the timing between the microphones stays as the library recorded it).
  Once done, the button becomes **ORIG. ATTACKS**: the samples' own attacks back at any time, even after SAVE. A line
  under KEY says how each key is aligned. (DRY never aligns the microphones with each other.)
- **Media player**: the pieces **BY TAGS** (Artist - Title) or **BY FILES**; a **DUPLICATES** virtual folder (the same
  piece twice in your folders - remixes, edits and live versions kept apart, an audio never paired with a video);
  **FOLDERS > Clean stems...** (the stems of pieces deleted, FAST when QUALITY is there, or the pieces you choose);
  **KEEP STEMS** (off: the separated tracks of a piece are deleted when you go on to another one, its lyrics kept - for
  a computer fast enough; LOCAL only). CANCEL beside PREPARE STEMS while it prepares.
- **Two computers (MASTER / FOLLOW) or a shared stems folder**: **STEMS READY** and the green / blue dots are the same on
  every computer (an index kept in the stems folder; **FOLDERS > Reanalyse the stems index** reads everything again);
  the follower's real progress on PREPARING n %; the master's lyrics language used by the follower; RESET LYRICS / RESET
  STEMS done on both.
- **LYRICS EDIT**: among the LRCLIB results heard equally well, the one whose length is closest to the piece's comes first.
- **Mac**: the main window's "-" puts it in the Dock.

## 11.4.0

**AUTO COLOR that never makes a piano metallic - every piano we tried sounds better with it.**

- **AUTO COLOR** (SAMPLER EDIT) asks two more questions: **Never brighter than the reference** (on by default) and
  **Never darker than the piano is** (off by default). Most libraries have many loud layers and few soft ones: AUTO
  COLOR darkens the soft notes as before, but no longer adds brightness to a forte that is already bright.
  **We recommend the default setting.**
- **MAKE (all microphones)**: a MAKE already running can no longer be broken by a second one (the other microphones
  were then never made); MAKE stays greyed until every microphone is done; the progress says which microphone, and
  of how many.
- **SAMPLER EDIT**: **MIX** hears every microphone together while you edit one (off: the edited one alone, neutral, as
  before); **SAVE SAMPLES** can be stopped (**STOP SAVING**).
- **Media player**: **FIND LYRICS (AI)** when a piece has no lyrics yet, **EDIT LYRICS**, and the stems' state as a button:
  **PREPARE STEMS** (a click separates the piece), **PREPARING n %**, **STEMS READY** (green).

## 11.3.8

**Better lyrics: a larger speech model, Whisper's slips caught, and FIND / REPLACE.**

- **LYRICS** now listens with **Whisper large-v3-turbo** (downloaded once, 1.6 GB): far fewer wrong words, almost as
  fast with a graphics card. Pieces already done: press ANALYSE again to hear them with it.
- Whisper's loops (the same word written again and again) are dropped, and two short words sung as one
  ("elle l'a") are found in time.
- **LYRICS EDIT**: **FIND / REPLACE** above the lyrics (NEXT, REPLACE ALL, CLEAR; UNDO takes it back); a line you add
  takes the time it is heard at; lines never pile up within half a second.
- **VIDEO** follows at once a change of times saved in LYRICS EDIT.
- **Fast bounce**: a silence in the music no longer makes it start again in real time - only a sound cut in the
  middle of a note does.

## 11.3.7

**Duets on stage: each singer's voice on its own, a ball over the words, lyrics that follow the version sung.**

- **Singers' buttons** under the stems: **LEAD / HE / SHE / 1 / 2 / 3 / 4 / BOTH / CHOIR** (the ones the lyrics use).
  Lit: heard; the others' voice is taken out - sing their part. Right-click **NO VOICE**: **CUT** and **BACK**
  (when the voice goes and comes back, -1200 to +1200 ms, -300 by default), **FADE OUT** and **FADE IN** (0 to 500 ms).
- **VIDEO**: **BALL** - a ball jumps from word to word over the line sung (SETTINGS; instead of the pale fill); lines
  never overlap; VIDEO follows a jump of the player at once. Marks **3** and **4** for four singers.
- **LYRICS EDIT**: a click on a line plays it at once; **◀ 1 / ◀ .1 / .1 ▶ / 1 ▶** (or the arrow keys) move a line,
  kept by SAVE; the line on the right shows its line on the left; **TIMES: AUTO / LRC / VOICE** - a cover sung slower or
  faster is timed on its voice, lines it does not sing are greyed (right-click: *Sung here*); words compared by their
  sound too; saved by itself before *Who sings each word...* and at its OK, so the change is heard at once.
- **LYRICS**: **MULTI** for a song in two languages (a pass in each); the singing found from its first phrase; the
  LRCLIB results ranked by what Whisper heard (**% heard** in the list).
- **BOUNCE ALL**: *From this piece to the end of the playlist*; it waits for the piece before, skips one that cannot be
  done (listed at the end) and shows the time left; long silences (pauses between movements) no longer make a
  bounce start again in real time.
- **MASTER / FOLLOW**: CANCEL on the master, RESET seen on the follower. Windows: the list of pieces no longer jumps
  back up while their tags are read.
- **ANALYSE DUO** is set aside in this version; the marks are put by hand (right-click a line, *Who sings each word...*).

## 11.3.6

**Karaoke for the stage: VIDEO, KARAOKE, FOR LIVE, duets - and lyrics that are found more often.**

- **VIDEO** (formerly SCREEN) and a **KARAOKE** button in the player: the lyrics shown in VIDEO or not (turned on, it
  opens VIDEO). As a window, VIDEO keeps 16:9; its options are in **SETTINGS** (colour, cover, split, fill, scrolling,
  text, band, size, offset). Full screen on the Mac's own screen hides the menu bar and the Dock.
- **The words are never cut**: a long line gets smaller, then takes more lines; the lines around it make room.
- **FOR LIVE** (a screen filmed with a phone): a thick outline around the letters, the line sung framed, the next line
  in full colour. **FILL OFF**: the whole line to sing lit at once.
- **Duets**: HE / SHE / 1 / 2 / BOTH / CHOIR at the start of a line, or for a few words inside it (*Who sings each
  word...*), each in its own colour in VIDEO.
- **LYRICS EDIT**: a **HEARD BY WHISPER** column (click a word: play from it), STOP, UNDO / REDO, DELETE LYRICS, the
  language beside ANALYSE; lines added or moved keep LRCLIB's times; the lyrics saved here stay when it opens again.
- **LYRICS** finds the words more often: Whisper starts at the first phrase sung (live recordings with a long intro),
  its notes such as "[Music]" are dropped, AUTO finds the language on the part sung the most, and it tries again
  (on the processor, then on the whole piece) before giving up.
- **Media player**: SEARCH by the tags (artist, title, album), a **TAGS** editor (right-click a piece; written into the
  file through FFmpeg), the pieces column wider or narrower, a double-click plays, *Show in Finder / Explorer*,
  **VOICE** and **PIANO** alone.
- **HOST tuning**: each key of the Piano Model is measured on its first partial when there is one - fewer false
  corrections in the treble with FIX KEYS.

## 11.3.5

**A media player made for the stage: FOLDERS and the pieces always in sight, a countdown, SPEED, karaoke like a film's credits.**

- **FOLDERS and the pieces beside the player**: at its left, your folders and virtual folders, and the pieces of the
  one chosen with their SEARCH, the same height as the player; a tab folds them. A **blue dot** beside the green one:
  the piece has its lyrics.
- **AUTO** (beside LOOP, off by default): off, a piece stays at its start when it ends - choose the next one yourself.
- **Countdown** before a piece played from its beginning (5 s; right-click PLAY: off, 5, 10, 20, 30 s), on PLAY and in
  big digits in SCREEN.
- **SPEED** (50 to 150 %): the tempo without changing the pitch, remembered for each piece. **TUNING** stays a
  varispeed (the cleanest); right-click on the A4: *Keep the original tempo*.
- **MEDIA pads** start at once and give the playlist back when they end; each pad can start at a chosen time.
- **SCREEN**: the album's **COVER** behind the lyrics, **SPLIT** (long lines in two, much bigger text),
  **SCROLL: CREDITS** (the lyrics roll on like a film's credits, up or down).
- **LYRICS EDIT** searches LRCLIB with the file's tags first (artist, title, album); a version edited otherwise (a
  shorter or longer instrumental) is now followed to the end.
- **NOISY 0-100 %** (SAMPLER EDIT > DRY): 50 % = 11.3.4's NOISY LIBRARY; above, stronger, with a warning - it can take
  harmonics and resonance with the hiss.

## 11.3.4

**Another computer separates when you ask; drop your pieces on the media player; NOISY LIBRARY.**

- **LOCAL / MASTER / FOLLOW** (right-click FAST / QUALITY, both computers on the same shared stems folder): the computer
  you play on is **MASTER**, the other one **FOLLOW**. NO VOICE / NO PIANO or LYRICS on a piece not ready yet is asked to
  the other computer, which shows the same piece, separates it at the quality asked, then makes its lyrics if asked.
  *Separating on <computer>...* is shown meanwhile, and the stems and lyrics appear on yours as soon as they are ready,
  without reloading the piece. If the other computer cannot find the piece (a folder not shared), it says so and the
  next click works on yours. LOCAL at each start.
- Stems and lyrics made by another computer are seen at once, without PREV / NEXT.
- **Drag and drop** (media player): audio or video files, a folder or an .m3u dropped on its window load as LOAD; audio
  or video files dropped on the main window open the media player.
- **NOISY LIBRARY** (SAMPLER EDIT > DRY / DENOISE / BODY): for libraries with a lot of hiss, removes the hiss DRY can
  bring out in the tail of the notes. Off by default.
- A .ptlset dropped on the window is named at once in the PRESET box.
- AUTO NAME reads layer names with a number attached (*1pp*, *2mp*, *pp1*); AUTO DYN1 / DYN2 keep the order of keys whose
  layers were all set by hand.

## 11.3.3

**LIVE STEMS: NO VOICE / NO PIANO within seconds, while the piece is still being separated.**

- **LIVE STEMS** (media player, beside FAST / QUALITY): a click separates the piece loaded slice by slice. The button
  counts down to the first slice, then the piece starts again from its beginning with NO VOICE / NO PIANO; the rest is
  separated while it plays (the part not separated yet plays as recorded). Right-click: **AUTO** (the shortest first slice
  with which the playing never catches up with the separation, from your computer's speed, learnt at each separation)
  or 10 to 60 s, and what turns on at 0 (NO VOICE, NO PIANO, both, or as chosen). Off at each new piece.
- **Separate on another computer**: a PC or a Mac can do the separations for the one you play on, through a stems folder
  shared on the network (right-click FAST / QUALITY).
- Another piece shown while the previous one is still separated: **PREVIOUS NOT FINISHED** in red.
- **LYRICS EDIT**: SAVED shown at once, **SAVE AND CLOSE**, **CLOSE** (without saving), **ANALYSE**; nothing can be changed
  while an analysis runs, and the window opens again with the new lyrics; it follows the piece playing (lyrics can no
  longer be saved into another piece's file). **LYRICS C.** when PianoToLife's lyrics were corrected.

## 11.3.2

**Windows: the session is always kept when PianoToLife closes.**

- The session (the instrument, its version ORIG. / DRY, the Piano Model, the last preset) is written as soon as the
  window closes, before anything else. On Windows, with folders on network drives, PianoToLife could stay running after
  its window was closed and the session was not written: it then reopened an older state (another version, another
  Piano Model, a preset renamed since not reopened).
- On Windows, the closing can no longer stay blocked: PianoToLife always ends a few seconds after its window is closed.

## 11.3.1

**A fluid media player on network folders, MIDI files played as in a DAW, and LISTEN on a range of velocities.**

- **Network folders** (a PC playing a Mac's shared folders, or the other way round): pieces, stems and lists on a
  network drive are now read in the background, so the window never freezes. On Windows, mapped network drives (M:,
  S:...) were not recognised as network drives before.
- **The next piece prepared while one plays**, with its stems and lyrics: NEXT and the end of a piece go on at once.
- **PADS in memory**: the files of the page shown are read beforehand, so a pad starts at once, even from a network
  folder.
- **Folders open at once**: a folder's list is kept while it does not change, and changing virtual folder is immediate.
  FOLDERS ticks the folder or the virtual folder you chose.
- **STEMS READY** shows a piece as soon as it is separated.
- **MIDI files played on one channel**, as a DAW track does: in a file whose sustain pedal is on another channel than
  its notes, the pedal now holds them (an option in LOAD MIDI's menu, on by default).
- **LISTEN** (SAMPLER EDIT) **from one velocity to another**: right-click LISTEN for a two-handle slider, with ALL, THIS
  LAYER and ITS BOUNDARY (the transition between the layer selected and the next one).
- The player's line names the real stems folder; a new piece starts exactly as it is (no fade-in); the loading bar no
  longer stays shown after EXPAND.

## 11.3.0

**FIX KEYS for pianos recorded out of tune, your hosted piano's tuning exported key by key, stems shared between two computers, and a cleaner media player.**

- **FIX KEYS** (TEMPERAMENT, SAMPLER mode): for a piano recorded with some keys out of tune. Each key's own error,
  apart from the piano's stretch and the temperament it was recorded in, is measured and corrected. The correction is
  shown beside its Tune in EDIT; your Tune is not changed. Any temperament and the Stretch then apply to clean keys.
  **Stretch 100 %** keeps the stretch this piano was tuned with, as a good tuner does; 0 % gives exact octaves.
  **AS RECORDED** plays the piano as recorded, and **CLEAR FIX** removes the corrections. Undoable.
- **The tuning of the hosted piano** (TEMPERAMENT, HOST mode): measured on its Piano Model: its A4, its stretch, and the
  keys off its line. Choose a temperament in **Tune it to**, with the Stretch and FIX KEYS, then **EXPORT** the table of
  corrections: a `.txt` key by key, to type into the hosted piano's own Tune of each key, and a Scala `.scl` + `.kbm`,
  for pianos that load Scala files. The values are rounded to 0.1 cent or 1 cent.
- **Check by ear** and the capture measure the samples as recorded, whatever temperament is played, so there is no
  false alarm after a temperament change.
- **Stems found by their content**: a piece that is moved, renamed or played on another computer finds its stems and
  lyrics again. Stems separated before 11.3.0 are found too. **Right-click FAST / QUALITY** to choose the stems folder:
  a folder shared on the network lets a Mac and a PC use the same stems.
- **Pieces and stems played from memory**, as DJ software does: the disk is free while you play. A folder or a virtual
  folder on the network is read in the background, so the player never waits for the network.
- **No click at PLAY or STOP.** The piano's REVERB, EQ and COMP also start from rest when switched back on.
- **"PianoToLife cannot keep up"**: audio dropouts are now told apart from a real change of the sound card's rate, with
  advice (buffer size, power plan) and a *Don't show again* option.
- **MIDI files**: pitch bend, tuning messages (RPN / NRPN) and SysEx meant for a sound module are ignored (an option in
  MIDI LOAD's menu). An old General MIDI file no longer detunes the piano.
- **STEMS READY** lists each separated piece once.

## 11.2.6

**Lyrics without separating, your windows on any screen, RESET STEMS / RESET LYRICS, and measured speeds.**

- **LYRICS without separating first**: on a piece not separated yet, LYRICS asks **BEST** (the voice separated first,
  the most accurate) or **FASTER** (the whole piece heard at once — handy on a computer without a graphics card; correct
  the result with EDIT). *Remember my choice*; changed in LANG's menu.
- **The window buttons open and close**: CHORDS, SCREEN, PADS, MAGIC VIEW and VIEW open their window, a second click
  closes it, and the button stays lit while its window is open.
- **A window lost on a screen switched off**: right-click on a lit button — **Bring it to this screen**, or **Move it to
  screen 2, 3...** (each screen with its size).
- **RESET STEMS** and **RESET LYRICS** (under FAST / QUALITY): the separated tracks, or the lyrics PianoToLife found, of
  the piece playing deleted, to make them again. RESET STEMS keeps the lyrics; a `.lrc` of your own is never deleted.
- **LYRICS on a laptop's graphics card** (Windows): Whisper took the first graphics card it found, often the laptop's
  integrated one; it now uses the dedicated card (NVIDIA / AMD) — about 6 s instead of about a minute for a piece of 3 min 25.
- The separation times shown are corrected: QUALITY about half of the piece's length, FAST about a quarter (M2 Pro).
- **Measured speeds**, and which computer for the stems: see the README (Requirements).

## 11.2.5

**PADS for the live, and your separated pieces at a glance.**

- **PADS** (left of FOLDERS): 4 x 4 pads on 5 pages that slide. Drop audio or video files on them — each pad shows the
  cover or a picture of the video — and play them with a click or your **MIDI controller (MIDI LEARN** per pad and for
  the pages; it works with the window closed). **MEDIA** pads play in the media player (stems, lyrics, SCREEN...);
  **PAD** pads play over everything and add up (their own level). **TOGGLE** (a click plays, another one stops) or
  **HOLD** (plays while held).
- **No pop, no click**: 100 ms fades when a pad starts or stops, and each piece of the player comes in smoothly.
- **STEMS READY**: a virtual folder that fills itself with the pieces already separated — and everywhere, a **green dot
  and bold names** show the pieces whose NO VOICE / NO PIANO is instant.

## 11.2.4

**Karaoke lyrics, no separation you didn't ask for, and Check by ear at any tuning.**

- **SCREEN karaoke**: the line sung fills as it is sung (on the words Whisper heard when they are there), and the lines
  glide up smoothly. **OFFSET** in SCREEN's bar: the lyrics shown up to 1 s earlier or later (for all pieces; the
  `.lrc` is not changed).
- **No separation you didn't ask for**: each new piece (and each start) begins with NO VOICE and NO PIANO off — nothing
  is separated without a click. CLEAN PIANO keeps your choice.
- **Virtual folders**: a virtual folder can be the source too — add a whole list to another one (Cmd / Ctrl + A, ADD).
- **Check by ear at any SR A4 Tuning** (thanks to a user's precise report): it measured the keys at the Piano Model's own
  pitch, so far from it (350 Hz...) it reported big differences that did not exist. It now follows SR A4 Tuning and
  Fine Pitch, and the unison of the high keys. Your Piano Models were right: nothing to capture again.
- The `.lrc` written by EDIT says where its times come from: Whisper, or LRCLIB.

## 11.2.3

**Virtual folders, the media at the LUFS you choose, and the DRY version kept.**

- **VIRTUAL FOLDERS** (in FOLDERS): **PLAYED**, the 500 pieces played last, newest first (remove what you don't want),
  and **your own lists**, named as you like, filled from your folders (with a search) or from anywhere on the disk.
  Only links: nothing is copied. Each list is an `.m3u` file (VLC, Music... read it too).
- **The media at the LUFS you choose**: the player's VOL starts at **0 dB** (it was -6 dB, under the LEVEL chosen), goes
  back to 0 dB when LEVEL or CEIL. changes, and a double-click puts it at 0 dB. First opening: LEVEL **-20 LUFS**,
  CEIL. **-7 dB**.
- **SAMPLER: the version kept** (ORIG. / DRY n): each instrument comes back with the version it played last — when you
  choose it again in the list, and when you come back from HOST mode (it came back as ORIG.).

## 11.2.2

**The MEDIA player becomes a practice studio: lyrics found and corrected, transposition, any format.**

- **LYRICS**: the lyrics of a piece found by listening to its separated voice (whisper.cpp with the Whisper *small*
  model, on your computer). The model (488 MB) is downloaded the first time. LANG: automatic, or the language sung.
  The `.lrc` goes beside the audio file (asked before replacing one), and SCREEN shows it. The LYRICS button lights up
  when the piece has its lyrics.
- **LYRICS EDIT**: the real lyrics from LRCLIB, aligned on the voice with PianoToLife's own engine
  (LRC SYNC when LRCLIB has its own times, SMART for a plain text). Choose another result, change the text, TAP, OFFSET,
  SAVE.
- **TRANSPOSE**: -6 to +6 semitones, its tempo kept, live, after the A4 tuning. A MIDI take stays in time; the stems,
  the BOUNCE with the audio, CHORDS and MAGIC VIEW follow. Remembered for each piece.
- **FOLDERS**: your folders of pieces as playlists, one click to switch. **Playlist SEARCH** (click the piece's name):
  as you type, without case, accents or punctuation.
- **FFmpeg (optional)**: when macOS or Windows cannot read a file, PianoToLife uses the FFmpeg installed on your computer
  (found by itself, or chosen in LOAD > FFmpeg). Files with several audio tracks: the track is asked once, then a
  right-click on the name changes it; each track has its own stems, lyrics, chords and levels.
- **SCREEN**: LYRICS ON / OFF (a video may already show its own words).
- **Quieter levels**: LEVEL and BOUNCE's Normalise also at -20, -21 and -22 LUFS; the media's CEIL. down to -7 dB, the
  bounce's true peak down to -7 dBTP.

**Internet:** PianoToLife uses the Internet only when you ask: to download the Whisper model once (from Hugging Face),
and when EDIT looks for lyrics on LRCLIB (only the artist, the title and the length of the piece are sent). Nothing
else, and nothing about you.

**Also in 11.2.2**

- **Every video shows its picture**: when macOS or Windows cannot decode a video's pictures (AV1 on a Mac M1 / M2 — many
  recent YouTube videos —, MKV, WebM, AVI...), PianoToLife decodes them with the FFmpeg installed on your computer, as it
  plays, with nothing written on the disk. Without FFmpeg, SCREEN says so instead of staying black.
- **Full screen on one screen only**: FULL SCREEN (SCREEN, CHORDS, MAGIC VIEW) now covers exactly the screen the window is
  on; the other screens stay as they are (the macOS full screen could turn them black).
- **Lyrics of videos found more often**: titles like "Song (Live at ... 1998) Alternate Version-(1080p60)" are cleaned
  before asking LRCLIB.
- **No more lags with very large folders**: the media player's playlist has its own file (it was inside the settings,
  read and written again at each piece). The settings file is cleaned at the first start.
- **No tooltips in the compact view**, made for playing.

## 11.1.7

**The standalone now watches the sample rate: another program can no longer put PianoToLife out of tune without you
knowing.**

- **Your preferred sample rate**: the standalone remembers the sample rate you choose in Options > Audio/MIDI Settings
  (never one imposed by another program). At start-up, if the sound card opens at another rate, PianoToLife sets it back
  and tells you, or tells you why it couldn't (another program holding the card).
- **Sample rate changed while playing**: when another program (a DAW opening a project at 48 kHz...) or the sound card
  itself changes the rate, PianoToLife follows and says so once.
- **And when nobody tells it**: some systems and drivers change the rate without telling the applications (more often on
  Windows). Everything then sounds out of tune. PianoToLife now measures the sound card's real rate itself and, if it no
  longer matches, offers **RESTART AUDIO**. It costs nothing in CPU.
- **BOUNCE: silence before the music** (right-click on BOUNCE): none, 0.5 s or 1 s, for a piece that starts on its very
  first note (some players cut the first milliseconds).

The VST3 and AU were already safe: the DAW sets the sample rate and tells the plugin, and PianoToLife recomputes
everything at the new rate.

## 11.1.6

**The diapason explained, takes named by their date, SYNC from REC — and lighter keys under the pedal.**

- **The diapason, said clearly**: at the end of a capture, when the piano is not at 440 Hz, PianoToLife says the A4 it
  detected and how the Piano Model plays it (HOST: stored at the absolute reference A4 = 440 Hz and retuned in real time
  to SR A4 Tuning; SAMPLER: the samples' own tuning). The .srpiano file explains it too (a new "tuningNote" line), and a
  SAMPLER capture writes its real "referenceA4Hz". Nothing changes in the sound.
- **Takes named by their date**: the save window of a take now proposes *P2L-date-time.mid*, as REC stopped from the MIDI
  controller does.
- **SYNC from REC**: right-click on REC → "REC and PLAY with the audio of the MEDIA player (SYNC)", the same setting as
  in the MEDIA window.
- **Keys kept by the pedal lighter** (a GitHub suggestion): with the velocity colours, the keys that only ring under the
  pedal are much paler, so the keys you play stand out.
- **Fix**: with the EQ panel open, REVERB's ALGO | IR buttons no longer cover the EQ curve.

## 11.1.5

**EQ1 shows the notes you play and balances your piano in one click (AUTO), MAGIC VIEW gets equal lanes, and a
capture is now right at any A4.**

- **EQ1 SHOW**: each key you play (or the MIDI player plays) appears as a line at its frequency on the EQ1 curve, with
  its 2nd and 3rd harmonics paler, its name and its Hz — at the A4 and in the temperament played. Play the note that
  bothers you, and you see where to place the EQ.
- **EQ1 AUTO**: the Piano Model loaded is compared with the default one (Steinway D274, well balanced), over the whole
  keyboard, and EQ1 gets the few points that bring it to the same balance — for example the bass boom of close
  microphones. Ordinary points: move them, change them or RESET.
- **Capture at any A4** (a GitHub report): with a hosted piano tuned far from 440 Hz (432, 409...), some fundamentals
  were lost and A4 could be measured wrong. The partials are now looked for around the tuning set before the capture,
  refined on the piano itself; a piano tuned to 409 Hz on purpose stays at 409 Hz. **Capture again** a Piano Model made
  from a piano tuned away from 440 Hz.
- **MAGIC VIEW: equal lanes** (a forum proposal): each octave cut into 12 lanes of the same width, one per semitone —
  every falling note has the same width and each black key is exactly its lane (the fronts of C, D, E are about 5 %
  narrower, as on some controllers).

## 11.1.4

**Separation twice as fast with FAST, a CLEAN PIANO you can set — and a fix for hosted pianos on Windows.**

- **STEMS FAST / QUALITY** (MEDIA: in the player and in CHORDS): **FAST** separates a piece about **twice as fast**
  (about a sixth of its length on a recent Mac, instead of a third), a little less clean; **QUALITY** is the best
  separation. Each is kept, and the better one already separated is played: switch to QUALITY and FAST plays on while
  QUALITY is separated. Your choice is remembered.
- **CLEAN PIANO** (formerly CLEAN) **with a strength slider, 0 to 200 %**: 100 % = as before; more takes the piano's
  remains out also where it dominates less (it may thin out instruments playing the same notes). A new strength is
  computed once from the separated tracks, in a few seconds. Works very well together with FAST.
- **Windows, HOST: Capture and Check by ear could freeze the window** with some hosted pianos (a GitHub report): the
  hosted piano is now switched to offline rendering the way VST3 plugins expect.
- **MAGIC VIEW**: the black keys' lanes are now darker than the white keys' (a forum remark).
- **PANIC in the compact bar** (a forum remark).

## 11.1.2

**MAGIC VIEW grows up: a real keyboard and a STAFF that reads the notes on a grand staff — and PLAY / REC from your
MIDI controller.**

- **MAGIC VIEW: a real keyboard** — the proportions of a real keyboard (black keys at their real places in the groups
  of 2 and 3), kept when you stretch the window, with relief; notes as wide as a black key, quieter colours and a
  strike line. The main window's keyboards are drawn the same way.
- **STAFF** (MAGIC VIEW): a grand staff above the falling notes — each note at its pitch on the treble or bass staff,
  its time across (a long note is a long line), scrolling past a red playhead, with the **key signature** found by
  CHORDS and the **accidentals**. No rhythm is guessed, so it reads a free take or a separated track as well as a MIDI
  file.
- **MAGIC VIEW (Media) before the separation**: OTHER reads the whole recording at once; PIANO and VOICE once the piece
  is separated. **sens.** is now a slider (fewer high harmonics read as notes). No pedals in this view.
- **MIDI controller for PLAY, REC, II, ◀ and ▶** (a GitHub suggestion): right-click on the button → **LEARN**, move a
  button, knob or pedal of your controller. Its CC is taken away from what you play (the pedals' CC never are). REC
  stopped from the controller saves the take at once (*P2L-date-time.mid*), no window.
- **Recent**: LOAD MIDI and the media player's LOAD... list the 5 pieces played last.
- **Velocity COPY** copies the curve as it plays, **CURVE included** — ready to reuse elsewhere.
- **TEMPERAMENT**: the status line says how far the treble and the bass move, each with its direction (a GitHub
  remark).

## 11.1.1

**MAGIC VIEW: the notes falling onto a keyboard — of a MIDI file, or of the piano, the voice or the other
instruments of a recording — and NEED NEW SR?: PianoToLife tells you when the Piano Model needs a new capture.**

- **MAGIC VIEW (MIDI)** — the **VIEW** button, right of LOAD MIDI (also in the compact bar), free: the notes of the MIDI
  file playing, or of the take you just recorded, fall onto a keyboard and light its keys when they sound.
  - **HANDS**: the left hand orange, the right hand blue (from the file's two tracks when it has them, otherwise
    guessed) — or **VELOCITY**: the notes coloured by their velocity (green, yellow, orange, red).
  - The **three pedals** move under the keyboard (half pedal included), and the keys you play light up.
  - **ahead**: how many seconds of notes you see coming.
- **MAGIC VIEW (Media)** — in the MEDIA player, once a piece is separated: the notes of its **PIANO**, its **VOICE** or
  its **OTHER** instruments (the bass in orange), read on the separated tracks and falling in time with the music
  (pauses, jumps, TUNING). It is a reading of the sound, not a transcription: **sens.** shows more or fewer notes. Its
  own window: both views can be open side by side.
- **NO VOICE / NO PIANO / CLEAN in the MEDIA player** too, under REC and PLAY, with the progress and CANCEL — the same
  switches as in CHORDS.
- **NEED NEW SR?** — a light at the end of the Piano Model line: **green** = up to date, **orange** = small changes,
  **red** = capture again recommended, **grey** = no record to compare with. Click it for what changed.
  - SAMPLER: the capture remembers the set, the microphones' MIX, COLOR and each key's level and balance, and compares
    them with your settings. Key tune, A4 and temperament need no new capture: the resonance follows them.
  - HOST: the hosted piano and its preset (and its parameters, for models captured with 11.1.1). Many pianos do not
    report their preset: use Check by ear.
  - **Check by ear**: 9 keys played silently in a few seconds and compared with the Piano Model (timbre, level, left /
    right balance). SAMPLER: anywhere; HOST: in the standalone.
- **Key colours** (right-click on the keyboard): orange, **velocity colours** (green, yellow, orange, red) or orange to
  red. Thanks for the suggestion on GitHub.
- **The MIDI player remembers** its file or playlist and the piece it was at, for the next start (ready, not playing).
- **PLAY and the media player**: a MIDI file never starts the media player any more, except a take recorded with it —
  then PLAY asks **With the audio** or **MIDI only**. REC still starts the audio with your take.
- **Contact**: pianotolife@outlook.com, at the bottom of the window and in the MEDIA window.

## 11.1.0

**NO VOICE / NO PIANO: take the singer or the pianist out of a recording and play in their place — separated on
your computer, once, and kept for the next time.**

- **NO VOICE / NO PIANO** (MEDIA, in the CHORDS window): the **voice** and / or the **pianos** (acoustic and digital)
  taken out of the piece playing, to play or sing in their place before a concert. Everything else stays the
  recording itself.
  - The piece is **separated once**, in the background, before you play — a progress bar and **CANCEL**; about **half
    the piece's length** on a recent Mac (Apple Silicon). It is kept in the **Stems** folder of your samples folder, so
    the next time is instant.
  - Then the two buttons switch **at once**, while playing; the **TUNING** applies to them too, and a BOUNCE with the
    media plays what you hear.
  - **CLEAN** (with NO PIANO): where the piano plays almost alone (an intro), its last remains are taken out too.
  - Nothing is exported: the separation is only for your own practice.
  - Works best on a **Mac with Apple Silicon** or a **PC with an NVIDIA RTX card** (Windows: the graphics card through
    Vulkan, otherwise the processor — much slower). On older computers it may be very slow and cannot be guaranteed.
  - **CREDITS** (in the CHORDS window): the separation model "MVSep Mega 53 Stems" by ZFTurbo and the engine
    BSRoformer.cpp, both under the MIT License.
- **CHORDS: BEATS by default** (the chords on the beats: the most stable). AUTO and FREE are still one click away; your
  choice is remembered.
- **The samples / stems folder** is asked once — the first time SAMPLER is used, or before the first separation.
- **HOST: a preset or session keeps its SR A4 Tuning, 440 Hz included** (saved with 11.1.0 or later, without ASSIGN to
  AU).
- **Fix**: the media player did not remember the last piece when one file had replaced another.

## 11.0.2

**HOST TEMPERAMENT without a new capture, BOUNCE ALL of a playlist, REC straight to audio, a slower capture for
slower computers, and the preset's A4 kept.**

- **HOST: TEMPERAMENT** (button on the SR A4 Tuning row): tell PianoToLife the temperament set in your hosted piano
  — Equal, historical temperaments or a **Scala .scl** file, with its tonic — and the temperament the Piano Model was
  captured in. The strings of the resonance follow it **without a new capture**. By default, **Original (as captured)**:
  nothing changes. The 12 offsets in cents are shown; kept in the preset and the session.
- **HOST: the preset's A4 wins**: a preset or session at 432 Hz stays at 432 Hz. The Piano Model's diapason is used
  only when the preset leaves 440 Hz.
- **BOUNCE ALL**: with a MIDI playlist, the BOUNCE options offer **All N pieces of the playlist** — one file each, in
  the folder chosen, never written over. STOP stops the series. The media player's recording is never in it.
- **REC straight to audio**: at the end of a take, save a **.mid** or a **.wav / .aiff / .flac** (the .mid is saved
  beside it, then the BOUNCE options open).
- **Capture Speed** (HOST): **Auto**, **x4**, **x2** or **x1 real time**. If a capture has to be redone or freezes
  with your hosted piano, choose a slower speed: the piano has more time to read its samples from the disk.

## 11.0.1

**MEDIA demo — try it for 3 minutes each time you start PianoToLife — CHORDS AUTO with the passing chords, and a fix.**

- **MEDIA demo**: click MEDIA, then **TRY**. Everything works for **3 minutes of playing** each time you start PianoToLife:
  audio and video, SCREEN with the lyrics, TUNING, LEVEL, REC and PLAY with the MIDI, and **CHORDS**. Discover chord
  detection made for piano: almost instant, on your audio and video accompaniments. (A BOUNCE with the media needs the
  password.)
- **CHORDS: AUTO | BEATS | FREE**.
  - **BEATS**: the chords on the beats found from the attacks — stable.
  - **FREE**: no grid, the chords follow the harmony alone — for free piano and rubato.
  - **AUTO** (default): the chords on the beats, **plus the passing chords between them** — the stability of the beats
    and the detail of free analysis.
  - The chord engine is updated: applause, empty bass, hollow chords, moving bass, hum, struck bass… are read better.
- **Fix**: PianoToLife could freeze when a piece was loaded again in the media player (at start, or coming back to a
  piece of the playlist). Update from 11.0.0 recommended.

## 11.0.0

**MEDIA: play your recordings and videos along with your piano — in tune, at the same loudness, recorded and bounced
in sync with your MIDI take, with the lyrics and the chords on screen.**

- **MEDIA** (standalone, left of LOAD MIDI): a media player in its own window, moved anywhere.
  - Audio and video files: WAV, AIFF, FLAC, Ogg, MP3, M4A, **MP4, MOV** (also WMV and AVI on Windows). One file,
    several, a folder or an .m3u playlist; previous / next, loop. The last playlist and piece come back at the next
    start.
  - **LEVEL**: every file played at the same loudness (**-14, -16 or -23 LUFS**), with one gain that never takes it
    over -1 dBTP. **CEIL.**: the media's own limiter (-1 to -3 dB). Piano and media together never go over -0.3 dBFS.
  - **TUNING**: the A4 of the recording is found (e.g. 438.6 Hz) and the file is played at the A4 you choose, from
    **432 to 448 Hz**: play along in tune with any record.
  - The media is heard only: it never goes through the piano's sound processing.
- **REC and PLAY with the MIDI (and BOUNCE)**: a visual count-in, then your MIDI take and the recording start
  together. PLAY replays both in sync (PAUSE and STOP too), and **BOUNCE can put the recording in the audio file**
  with your piano. The recording's name, place and tuning are kept in the MIDI file.
- **SCREEN**: a window for a second screen, resizable, full screen with a double-click:
  - the **video**, in time with the player;
  - the **lyrics** of the song from a **.lrc** file of the same name beside it, over the picture — colour, text
    opacity, a see-through band, size.
- **CHORDS**: the chords of the piece, found by analysis, **scrolling in time with it** on its beats, with its key
  and its tuning; colour and zoom.
- **MIDI loop of one piece**: LOOP now also repeats a single MIDI file.

MEDIA is an **option: 29 EUR or 29 USD minimum — one payment, no subscription**. At the first click on MEDIA a window shows what it does and the PayPal
link; write "Media" in the PayPal message and you will receive the password by e-mail (no password after 24 hours, or
no PayPal in your country: write to **pianotolife@outlook.com**, we will find another way). Everything else in PianoToLife
stays free.

## 10.9.9

**Pan per key with AUTO, a Recorded Room that switches itself off on a dry piano, and EXIT of EDIT.**

- **Pan per key** (SAMPLER > EDIT, key panel, under Tune): move a key left or right — **L 100 %** to **R 100 %**. One
  side is lowered and nothing is mixed, so the stereo image of the note is kept. **ALL C** puts every key back to the
  centre. It is saved with the instrument, each version of the piano its own.
- **Pan AUTO** (optional, not for every recording): for pianos whose neighbouring keys do not sit at the same place
  (spaced microphones, few partials in the treble).
  - It measures the left / right of every key and finds the piano's own line from the bass to the treble. Its slope
    and its ends are kept, and no position of the microphones is guessed.
  - Only the keys clearly off that line are brought back onto it; the others go to the centre.
  - The result window has an **AMOUNT** (70 % by default), heard at once while you play.
  - Cmd/Ctrl+Z if the recording sounded more natural.
- **Recorded Room AUTO CAL**: when it finds no room in the sound (close microphones, a DRY version), it now **switches
  Recorded Room off** — there is nothing to match. Put the whole piano in a room with the REVERB. When a room is
  found, Recorded Room is ticked again.
- **EDIT: EXIT** (was BACK). With changes not saved it asks first: Save and exit, Exit without saving (nothing is
  lost), or Cancel.
- **Chord display**: Cmaj11 and Cm(maj11) (before, C E G B D F showed Cmaj9).

Manuals updated for 10.9.9: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) · [Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.9.8

**Versions of the piano: ORIG., DRY 1, DRY 2, DRY 3, each with its own settings — see what you changed and undo it,
and a window that fits small screens.**

- **Versions of the piano** (SAMPLER): a piano now has up to four versions — **ORIG.** and **DRY 1 / 2 / 3** made with
  DRY / DENOISE / BODY. A version is the **whole piano**:
  - **MAKE** processes **every microphone** at once (before: microphone by microphone). It replaces the version
    playing, or makes a new one beside it to compare.
  - Choose the version **after the instrument's name in the title** (ORIG. / DRY n), or with **PIANO PLAYS** in the
    DRY panel.
  - **Each version keeps its own settings** — mapping, EDIT options, every setting — so DRY 1 can be tuned by ear
    without touching ORIG. Just SAVE: the list still shows the instrument once.
  - Rename, Move to the Trash and SAVE AS take the versions along. A protected library's instruments are never
    overwritten: SAVE AS under your own name.
- **What did I change?** Hover over the PRESET box while its **\*** is shown: the **last modifications** are listed
  ("Release Level: -2.0 dB → +1.5 dB"…). **Right-click** the box: **Undo** the last one, or **Undo all** (RELOAD).
- **Modified**: the **\*** now stands **before** the name, which turns to *italics* (never cut). Dropping a preset or
  an instrument on the window, or changing version, now asks first too: lose the changes, **Save first**, or Cancel.
- **Small screens**: new view sizes **70 / 60 / 50 %**. At the start, if the window does not fit
  the screen (e.g. a 1080p laptop with Windows display scaling at 125 % or 175 %), PianoToLife takes the largest size
  that fits. The standalone window keeps its title bar on the screen. The lists stay readable at every size.
- **13th chords** in the chord display: Cmaj13, C13, Cm13.

## 10.9.6

**Plug-ins...: your own VST3 folders, the standard ones left out if you want, a clean list — and HOST | SAMPLER in the
compact bar.**

- **Plug-ins...** (HOST, beside SCAN; called Add VST3 before):
  - **Other location...**: a .vst3 or a whole folder anywhere is now **remembered**, and **SCAN looks there too**
    (before, a full SCAN forgot it).
  - **Locations scanned**: untick **Standard VST3 folders** to scan only your own locations; forget one with a click.
  - **Remove from the list**: an instrument you do not want, kept out of the next scans too (VST3 and AU).
  - **FULL reset SCAN**: everything back to the start, then SCAN.
  - These are settings of your computer, not of a preset.
- **Compact view: HOST | SAMPLER** where the pedal mode was: switch mode and choose your presets in either without
  opening the full window (the pedal mode stays there).

## 10.9.5

**Up to three dry versions of a set to compare, clearer DRY, and two fixes.**

- **Dry versions** (SAMPLER > EDIT, DRY / DENOISE / BODY): MAKE now asks whether to **replace** the dry samples of a
  microphone or make a **new version** beside them (`-dry2`, `-dry3`: three at most), to compare processings — e.g.
  DRY 100 % against DRY 60 % with BODY. Beside **-DRY**, a list shows the versions on the disk with the settings each
  was made with; choose the one played, or **delete** one. The original samples are never touched, and presets keep
  ORIGINAL / -DRY and the version chosen.
- **DRY / DENOISE / BODY is optional**: an extra processing of a set already saved. Clicking MAKE before **SAVE
  SAMPLES** now explains it (before, the reason was hidden by "no -dry samples yet"). The Sampler Manual gives the order
  from a raw library to a finished piano without it, and the dry version as an option.
- **Switching ORIGINAL / -DRY no longer measures AUTO BODY again** (it measures the original samples, which do not
  change): with thousands of samples this saves minutes.
- **STOP** beside MAKE, while MAKE or the AUTO BODY measure runs: MAKE writes nothing (the originals are untouched),
  the measure stops and BODY goes back to OFF.
- **AUTO BODY: use LAYERS first** — it keeps the small differences between keys that make a real piano; LAYERS + KEYS
  is for recordings uneven from key to key because of the recording itself (manual and tooltip).
- **Fixed**: a new sample set saved under the name of an existing instrument inherited that instrument's settings
  (its Piano Model of another piano, MIX, AUTO CAL…), so it sounded wrong. A set saved over its own instrument still
  keeps its settings.

Manuals updated for 10.9.5: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.9.4

**TEMPERAMENT: play your sampled piano in any temperament — measured on your samples, the resonance follows. The
diapason of a hosted piano detected.**

- **TEMPERAMENT** (SAMPLER, main window, on the SR A4 Tuning row): PianoToLife measures the temperament your samples
  were recorded in, from the pitch of every key, and plays the piano in the one you choose — **Equal, Pythagorean,
  Just intonation, Werckmeister III, Kirnberger III, Vallotti, Young, Meantone 1/4, 1/3, 1/5, 1/6, 2/7 comma**, any
  **Scala file (.scl)**, or your own: **click a value of the Shift row and type it**. **Tonic**, **Stretch** (100 % =
  the stretch the piano was tuned with, 0 % = none), **Diapason A4** with **RESET**, and **AS RECORDED** to go back.
  **Export as a Scala file** saves the temperament played.
  - **The samples are never changed**: each key gets an offset added to its Tune and keeps its own small differences.
  - **The sympathetic resonance follows**: every free string is tuned like its key, and the strength with which a note
    excites another string is computed on the strings as tuned — with a pure third, its strings ring more, as on a
    real piano.
  - Not in EDIT, so it works on a set protected by a password; saved in the set, presets and sessions. Pitch bends
    and tuning messages of MIDI files are not used.
- **HOST: the diapason of the hosted piano is detected.** The Piano Model capture measures the hosted piano's A4 and
  shows it in **SR A4 Tuning** (a piano at 437 Hz reads 437.0 Hz). The model is stored at A4 = 440, so it stays right
  when the diapason changes; with **ASSIGN to AU**, the hosted piano gives the value. In HOST, the **TEMPERAMENT**
  button explains how the resonance follows the hosted piano's temperament: one Piano Model per temperament.
- **The resonance is always tuned like the piano you hear**: in SAMPLER it now follows the Tune of each key, and the
  capture always measures the samples as recorded. **Your Piano Models are still good** — only capture again one made
  in SAMPLER with SR A4 Tuning, Transpose, Fine Pitch or the Tune of keys changed, or in HOST with SR A4 Tuning not at
  440 Hz.
- **EDIT: ALL 0** at the end of the Tune row puts every key's Tune back to 0 (one UNDO step).
- **ALIGN ATTACKS** with many layers and XCOLOR: each key is centred on 3 ms again (the small phase shifts between
  layers no longer add up, at most 1.5 ms off).
- **Fixed**: at 80 % or 90 % zoom, the picture of a sample set could stay mixed with the previous one after changing
  the preset.

Manuals updated for 10.9.4: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.9.3

**AUTO BODY: the fundamental of every sample made coherent — the piano's own voice, as the microphones lost it.**

- **AUTO BODY** (SAMPLER > EDIT, button **DRY / DENOISE / BODY...**): a real piano has a logical proportion between
  the fundamental of each note and its upper partials — very low in the bass, high in the treble, falling a little
  from pp to ff. Recordings break it: a layer recorded another day, close microphones, a room mode. AUTO BODY measures
  it on every sample and moves each fundamental (its own band only) towards **the piano's own coherent proportion** —
  no other piano is used as a reference.
  - **LAYERS**: the layers of each key made coherent; the character of every key kept. **LAYERS + KEYS**: each key
    also brought towards its neighbours (more even, a little less individual). At most ±6 dB; **AMOUNT** 0–100 %.
  - **GLOBAL** (0 to +6 dB): the fundamental that close microphones lose (it is radiated by the whole soundboard and
    builds up at a distance), given back to every note up to C5, fading out at C7. Often a piano then needs less
    volume: part of the loudness we hear is the fundamental.
  - Listen first (**> PROCESSED**), then **MAKE**: it is written into the -dry with DRY and DENOISE, or alone. No CPU
    when playing. The attack stays the original (the change fades in from the strike). Nothing clips: when needed, the
    -dry is written lower by one value and given back when played. The original samples are never touched.
- **Ambience is now Recorded Room**, right under SYMPATHETIC RESONANCE: the room recorded in your samples, detected
  by AUTO CAL and given only to what PianoToLife adds (resonance, release, noises) so that it blends with the piano. It
  is not a reverb: REVERB (ALGO or IR) puts the whole instrument in a hall. Presets and sessions open as before.
- **UNDO / REDO say what they undo** (EDIT): every step is named (*UNDO: AUTO DYN2*), and a right-click lists the
  last 30 steps to go back to just before the one you choose, in one go.
- **From a raw library to a finished piano**: the Sampler Manual now gives the order of the tools — DRY / DENOISE /
  BODY, a new Piano Model capture, AUTO DYN, AUTO COLOR, BALANCE, AUTO RELEASE, AUTO CAL, then the room (ALGO or IR).

<i>SAMPLER EDIT (10.9.3): the DRY / DENOISE / BODY panel on a 3-layer grand — DRY takes the room out, AUTO BODY makes
  the fundamentals coherent (AMOUNT, GLOBAL), MAKE writes the -dry samples, then ORIGINAL or -DRY for each microphone.</i>
</p>

Manuals updated for 10.9.3: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.9.2

**REVERB IR: put your piano in a real hall, with your own impulse responses; VOL saved with the preset.**

- **Reverb ALGO | IR** (beside REVERB's DEFAULT): **ALGO** is PianoToLife's Piano Hall; **IR** is a convolution
  reverb with an **impulse response** of your choice — a real concert hall, a church, a plate, a classic reverb unit.
  With a piano made dry (SAMPLER DRY, 10.9.0), it gives your samples a real room.
  - Click **IR**: choose an IR, **LOAD IR...** a WAV, AIFF or FLAC you downloaded (it is copied into the
    `Impulse Responses` folder of your sample sets folder) or **Open IR folder** — folders inside it, up to three
    levels, become sub-menus.
  - **Mono, stereo and true stereo** (4 channels, or a pair of files "... L" / "... R": choose either, both are
    taken), any sample rate, up to 10 s. B-format (ambisonic) files are not read.
  - The level is matched to the Piano Hall: switching ALGO / IR keeps it. **DECAY** shortens the IR's tail, **DAMP**
    makes its treble die sooner; MIX, PRE and LEVEL as usual. No latency.
  - A preset keeps the IR's name only (each user uses their own files); if the file is missing, the Piano Hall plays
    and the button reads **IR ?**.
  - Free IRs: [Voxengo](https://www.voxengo.com/impulses), [OpenAIR](https://www.openair.hosted.york.ac.uk/?page_id=2)
    (real halls, use the stereo files), [Airwindows](https://airwindows.com/airwindows-impulses); commercial libraries
    delivered in WAV work too.
- **VOL is saved** with the preset, the instrument and the session, as the Ceiling (presets saved before open at
  0 dB). ALL DEFAULT puts it back to 0 dB.
- **Encrypted Kontakt samples**: `.ncw` files of a protected library keep the extension but cannot be read; a popup
  now says so when they are dropped, instead of nothing happening.

## 10.9.1

**AUTO DYN tells you which Samples setting suits your library; type a value in VOL, CEILING and WIDE; Multicore safer on Windows.**

- **Which Samples setting suits your library** (SAMPLER > EDIT, AUTO DYN1 / AUTO DYN2): before the AUTO DYN window, a
  message says what the **raw samples** show — whether the loudest layer peaks at the same level on nearly every key
  (a normalised library: a real recording varies from key to key), how far apart A4's layers are compared with a real
  piano for the same change of colour — and whether the **Samples** setting used (auto / Normalised / Not normalised)
  suits it. If it does not, **one click sets the advised one and runs the same AUTO DYN again** (or keep the result).
  Works whatever the number of layers.
- **VOL, CEILING and WIDE**: **click once to type a value**, double-click for the default, drag as before.
- **Enable Multicore Processing**: safer with Cubase and Studio One on Windows (the cores PianoToLife uses now run at
  the same audio priority as the DAW's, and PianoToLife never waits for a late one). It is now a setting of your
  computer: **a preset never changes it**, and a new instance starts with your last choice (a DAW project keeps its
  own). If your DAW ever freezes, untick it and please tell me your DAW, its version and your CPU.

## 10.9.0

**Take the room out of your samples: SAMPLER DRY / DENOISE.**

Born from our research on modelling recordings of real pianos, this is one of the most powerful functions of
PianoToLife: a piano recorded in a room that rings too much, or that does not suit your music, can now be freed of it
and placed in the room you choose.

- **DRY** (SAMPLER > EDIT, button **DRY / DENOISE...**, for the microphone selected): PianoToLife finds the partials of
  every note on the sample itself and keeps their real content — the beating of the unison strings included — and
  takes out what lies between them: the room, the hiss, part of the body. **The strike stays the original**: DRY
  waits until the knock, the case and the neighbouring strings have faded (80 to 600 ms, measured on each sample), then
  comes in gradually, so **100 % is safe**. Then put a light Ambience back: one clean room for everything PianoToLife
  plays and adds.
- **DENOISE**: light and careful — the hiss is measured on each sample and lowered by 12 dB at most, smoothed in time
  so that it never warbles.
- **Listen before you make it**: choose a key and a velocity — **A6** by default, the room is easiest to hear in the
  treble; with SHOW BY MIDI, the key you play — and compare **ORIGINAL** and **PROCESSED**.
- **MAKE "<name>-dry"**: the samples of the microphone, processed, go into a separate container beside the original one,
  in **24-bit FLAC** (lossless: the cleaned tails go below the 16-bit floor). **The original samples are never
  touched**; MAKE always starts again from them.
- **MIC n plays: ORIGINAL / -DRY**, microphone by microphone, saved with the instrument and the preset. If the -dry file
  is gone, or a sample is missing in it, the original is played — and the -dry comes back with the file. A -dry file
  beside the original is found on its own.
- **After switching to -DRY: make a new Piano Model capture (.srpiano), then run AUTO CAL of Resonance and of Ambience
  again** — they were measured on the sound with its room. The Ambience AUTO CAL then finds no room (Room Small): choose
  the room you want.

- **RANGE** (AUTO DYN window, once the analysis is done): the dynamic range of the whole keyboard, **−10 to +10 dB** —
  as between a finely regulated piano and a less even one. v127 does not move, the layers played stay the same: only
  the levels change, along the reference curve. A new AUTO DYN puts it back to 0: set RANGE after the analysis.
- **AUTO COLOR follows RANGE**: a velocity made softer is aimed at a darker colour, a louder one at a brighter colour,
  as on a real piano.
- **AMBIENCE AUTO CAL** now recognises a piano made dry: no room found, Room Small.
- **SFZ and Decent Sampler import**: much faster for instruments with many regions on the same files.
- **Fix**: after several saves, MAKE or big pianos loaded in a row, the sound could stop until PianoToLife was reopened.
- Instruments saved with 10.9.0 still open in older versions, with their original samples (without RANGE).

## 10.8.1

**OUTPUT: stereo, swap or a real mono; an output level meter; a stereo width for each microphone.**

- **OUTPUT** (in place of the SWAP L-R box): **STEREO**, **SWAP** (the audience's side), **MONO** (left + right),
  **MONO L** / **MONO R** (one side on both outputs: with spaced microphones the sum sounds hollow, one side does
  not). For a single speaker, a stage monitor or a mono PA. HOST and SAMPLER, everything PianoToLife plays. Loading a
  preset never changes it; ALL DEFAULT puts it back to STEREO.
- **Level meter**: what really goes out, after VOL, OUTPUT and the Ceiling — L / R, RMS body, peak line, highest peak
  held, red above −1 dBFS. Light on CPU.
- **One output line**: CEILING, OUTPUT, VOL and the meter now sit together on the DAMPER MECHANICS title line, in the
  order of the sound. In the compact view: VOL, OUTPUT and the meter in the right column.
- **MIX (SAMPLER): Stereo for each microphone**, in place of Pan and Width: drag the **L** and **R** points where the
  left and right channels should go, or drag between them to move the whole image — apart = as recorded, closer =
  narrower, crossed = mirrored, together = mono at that place. Constant power: the image moves without losing level.
  **WIDE** (100–200 %) widens beyond the recording. Older instruments are converted.

## 10.8.0

**AMBIENCE AUTO CAL: your piano's own room; una corda LEVEL / TONE; a large velocity curve with your keyboard's range.**

- **AMBIENCE AUTO CAL** (next to Ambience, under the Resonance Level one): PianoToLife plays a few high notes held and
  listens between their partials, where only the room rings. It finds how long your piano's room rings and how loud
  it is, and sets the new Room **Auto** (its level shown, e.g. *Auto +3 dB*). Everything PianoToLife adds — the
  sympathetic resonance, the release, the noises — then rings in the same room as your piano, at the same level; your
  piano's own sound is never touched. A few seconds offline in the standalone, about 25 s in a DAW. Very dry
  microphones: no room found, Small. After a Piano Model capture, AUTO CAL now offers the resonance level, then the
  room. The button stays lit once the piano was analysed.
- **Ambience slider: −6 / +6 dB** around Default (it was ±3 dB).
- **Una corda LEVEL / TONE**: **click the SOFT pedal** in the damper mechanics view (it reads *settings*): how much the
  soft pedal lowers (LEVEL) and darkens (TONE, SAMPLER) the notes, to your taste and your piano. 0 = as measured on a
  concert grand; LEVEL also sets the ring of the unstruck string (SAMPLER and Simu).
- **Large velocity curve**: the icon next to *sent* opens the velocity curve in a large, resizable window, for fine
  adjustments.
- **KEYBOARD range** (at the bottom of the large curve): type min / max, or **LEARN** your softest and loudest notes.
  The velocities your keyboard really sends are stretched onto the whole curve, so a keyboard that never reaches 127
  still plays every layer — the calibrated CAL curves included. Live playing only (not the MIDI files). **FULL**, the
  velocity DEFAULT and ALL DEFAULT: back to 1–127. Kept for this computer, whatever the preset.

## 10.7.1

**SAVE, preset right-click, MIDI files that no longer touch your volume.** (10.7.1 was not released on its own.)

- **SAVE** (between RELOAD and SAVE AS): saves over the preset (HOST) or the instrument (SAMPLER) shown, without a
  window. "SAVE AS..." is now SAVE AS.
- **Right-click on the PRESET box**: rename the preset / instrument shown, or move it to the Trash (with a
  confirmation; an instrument's .wptl samples stay).
- **FOLDER** in SAMPLER mode opens the current instrument's folder (it always opened the HOST presets folder).
- **LOAD MIDI menu**: "Ignore volume, pan, expression, effects and bank changes in MIDI files" (on by default,
  remembered): a MIDI file can no longer change your instrument's volume; the keyboard is never filtered.
- Once a piano is loaded, Open / Close read **Show piano / Hide piano** (it stays loaded).

## 10.7.0

**Offline BOUNCE and capture, VOL / SWAP L-R, the MIDI playlist and the modified preset.**

- **Offline BOUNCE** (standalone): BOUNCE now renders as fast as your computer can (**Auto**), or at x4 / x2 / x1
  (real time). After choosing the file, a window sets the **format** (WAV, AIFF, FLAC or CAF), the **resolution**
  (16 or 24 bits, 44.1 kHz) and the **speed**. In SAMPLER mode it waits for the disk before each block: exact at any
  speed. In HOST mode the hosted piano is told it renders offline, as in a DAW; if it cannot follow, the bounce is
  redone in real time.
- **Offline Piano Model capture** (HOST, standalone): rendered the same way, much faster. The progress bar stays until
  the new model is loaded and AUTO CAL is offered.
- **VOL and SWAP L-R** (by the Ceiling, and in the compact view): a listening volume (-40 to +12 dB, before the
  Ceiling) that is never saved - back to 0 dB at each preset or instrument, so the real level stays in the
  instrument - and a left / right swap (the audience's side).
- **MIDI playlist**: click on the MIDI line to choose a piece.
- **Modified preset**: a * after the preset's name when a setting has changed. Loading another preset, RELOAD or
  switching HOST / SAMPLER asks to save first, and each mode comes back with its own last preset.
- **VELOCITY / CAL**: a layer found within the Silent Key velocities (never sent) is shown in grey, no longer counted
  as "not reached", and CAL gives the keyboard to the real layers only.
- Double-click on VOL / CEILING: back to 0 dB / -1 dBFS.

Manuals updated for 10.7.0: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.6.3

**SAMPLER: a real voicing (MEDIUM, HAMMER), XCOLOR for few-layer pianos, and LISTEN.**

- **Voicing**, on its own row in SAMPLER EDIT: **MEDIUM TIMBRE** for the middle velocities (mp to mf) joins SOFT and
  HARD, and **HAMMER** sets the hardness of the hammers for the whole piano - lower, a piano you find too bright becomes
  softer, as if a technician had voiced its hammers. Measured on the reference piano's voicing; timbre only, the level
  does not change.
- **AUTO COLOR** now sets SOFT, MEDIUM and HARD together, and first asks which zones to set (all three by default).
- **XCOLOR - Real layers transition enhancer**: at each boundary two layers blend over a few velocities, so a piano
  with only a few layers goes from one real strike to the next smoothly. Never more than two layers at once. Then run
  ALIGN ATTACKS: it also puts the layers in phase. Off by default; 16 is a good start.
- **LISTEN**: plays the key shown from velocity 1 to 127, to hear its transitions as you will play them.
- In SAMPLER mode the layer detector (ANALYSE / EXPORT) is hidden: the layers are already known.
- Compact view: the listening parts show their "=" / "+" again, and the bar is always shown at 100 %.

Manuals updated for 10.6.3: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.6.2

**Playback from a clean piano, PAUSE for the MIDI player, and AUTO DYN in two.**

- **A playback starts from a clean piano**: when your DAW starts or jumps to another place, and at the standalone's
  PLAY / BOUNCE, the same passage now always sounds the same, wherever you start it. Live playing is unchanged.
  PANIC also clears the caught strings.
- **MIDI player**: a **PAUSE** button (II) - click again to go on from there - and MIDI files can be **dropped on the
  window** (one, several = a playlist, or an .m3u).
- **SAMPLER EDIT**: **AUTO DYN1** (global, as before 10.5.6, for libraries recorded evenly) and **AUTO DYN2** (key by
  key, for uneven ones). **UNDO / REDO** are now just above the key's settings. **AUTO RELEASE** first asks whether
  Undamped Keys Above is really your piano's last damped note, and lets you change it.
- **SAMPLER**: an instrument is always named by its file (one saved under a new name could come back with its old
  name), and the instrument list no longer shows "Last Session".
- **Compact view**: the preset / instrument list.

Manuals updated for 10.6.2: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.6.1

**Pedal: a quick re-pedal now catches the note again, and the caught strings fade like the real note.**

- **Re-pedal catch fixed**: a key released with the pedal up, then caught by the pedal a few milliseconds later, was
  not caught again at the next pedal dip - the note died. It is now caught again at each dip, like on a real piano.
- **Caught strings fade like the real note**: they used to decay far too slowly early in the note. They now follow the
  decay of the note itself, measured while it plays (HOST and SAMPLER). In SAMPLER mode a quick pedal dip now matches
  the reference piano closely.
- **Less memory in HOST mode**: the SAMPLER instrument's samples are no longer loaded while you are in HOST mode. They
  load when you switch to SAMPLER and leave the memory when you go back to HOST.

## 10.6.0

**SAMPLER instruments like Kontakt: a `.ptlset` and its `.wptl`, with the bank's picture.**

- **Two files per sampled piano**, like a Kontakt `.nki` and its `.nkx`: the **`.ptlset` is the instrument** (the
  mapping as you hear it and every PianoToLife setting), always beside its **`.wptl`** (the encrypted samples). In
  SAMPLER mode the **PRESET list shows the instruments** of your library and **SAVE AS** saves the instrument beside its
  samples; several instruments on the same `.wptl` are your variants. The instrument's name is shown large.
- Your **`[SAMP]` presets are converted** into instruments the first time (the old files go to the Trash).
- **SAVE SAMPLES** (SAMPLER EDIT, was SAVE SET) makes the `.wptl`. Saving over an instrument of other samples asks
  first. The set list, Load set and SAVE AS VARIANT are gone; PASSWORD stays.
- A `.ptlset` opens by **double-click** (standalone) or **drag and drop**. The library folder is asked the first time
  you use the SAMPLER.
- **PICTURE...** (SAMPLER EDIT): the picture of the sample bank, kept encrypted in its `.wptl`, shown in the main window
  in place of the strings photo.
- In SAMPLER mode the status line no longer names the hosted piano.

Manuals updated for 10.6.0: [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.5.6

**AUTO DYN places every key, and the SAMPLER EDIT tools in the order to use them.**

- **AUTO DYN listens to every key** and places its layers on the reference curve (Grand D / Grand B / Upright),
  whatever its number of layers, then smooths the boundaries with the neighbouring keys and levels them. Libraries
  with uneven velocities from key to key, manually sampled pianos, or a layer missing in a register now play evenly
  along the keyboard. A4 stays the anchor; key gains (BALANCE) are kept. The AUTO DYN curve is now shown relative
  (0 dB = A4 at v127).
- **SAMPLER EDIT**: the tools are in the order to use them, with > between them: FILL GAPS > ALIGN ATTACKS >
  AUTO DYN > FIX STEPS > AUTO COLOR > BALANCE > AUTO RELEASE.
- The listening part **Pedal FX** is now called **Half/rel/catch Pedal**.
- **Pedal catch**: with the pedal fully up for more than 220 ms (was 300 ms), the caught strings are now really
  damped - closer to the reference piano. Quick pedal changes are unchanged.

## 10.5.4

**Fix: unorthodox MIDI file endings (BOUNCE / PLAY / REC).** A file ending with notes still held now rings out to
the end instead of being cut.

## 10.5.3

**The HOST pedal without Release, and a listening selector you can combine.**

- **HOST mode: half pedal and late pedal catch now work even with Release Level off.** The pedal keeps its own
  strings: no release sound, but notes held by a half-lifted pedal and notes caught late by the pedal still ring as
  they should, for about the same CPU. With Ambience on, these strings also feed the room.
- **Listening selector**: *Full Piano = Piano Only + Half/rel/catch Pedal + Symp Res + Release + Noises + Ambience*. Light one or
  several parts to hear only them - they add up; with none lit you hear the full piano. The selection is kept in the
  preset / session. (Release includes Felt-Contact; Noises = Key Noise and Pedal Noise.) The old right-click menu is
  gone.
- Release Level tooltip: in HOST mode the pedal keeps its strings even when Release is off.

## 10.5.2

**Three automatic tools - the right resonance level, the right colour, the softest velocities put to use - and a truer half pedal in HOST mode.**

- **AUTO CAL** (next to Resonance Level): PianoToLife holds A3 silently, plays A4 once and measures how loud the
  resonance is compared with the piano's own sound. Resonance Level 0 dB is then calibrated on the piano and the
  resonance model you use: the same balance as the reference, whatever the piano, its volume, the sample set level or
  the model. **If your recaptured .srpiano or your sample sets sounded too weak in resonance, run AUTO CAL once.**
  - Takes about 3 s; don't play meanwhile. Resonance Level still turns it up or down around it.
  - HOST and SAMPLER each keep their own calibration, saved in the preset / session; DEFAULT puts them back to 0.
  - The button is lit while a calibration is in use; its value is shown on the Piano Model line.
  - After a capture, PianoToLife offers to run it on the new model. Pedal Noise keeps its own level.
- **AUTO COLOR** (SAMPLER EDIT): sets SOFT COLOR and HARD COLOR so that your layers open up from soft to loud like the
  reference piano (brightness measured on A2, A3, A4, A5 at 13 velocities). Only the shape counts: a piano keeps its
  own character, brighter or darker. Run it last: AUTO DYN, FIX STEPS, AUTO COLOR. UNDO puts the sliders back.
- **AUTO DYN uses the softest velocities**: pp layers recorded softer than the reference ever plays are no longer piled
  at v1-v8 - they are spread from v1 up to the first layer above v16, their levels set on the reference curve.
  Libraries with very soft layers (and even the most detailed ones) gain real, playable pianissimos.
- AUTO DYN now listens to the layers with SOFT / HARD COLOR, as they are played.
- **Half pedal in HOST mode**: a note held by a half-lifted pedal now dies away like the real note in its first
  seconds (it rang on far too long at mid pedal). HOST and SAMPLER now behave alike from CC 61 to 75.
- The built-in resonance model is labelled **default V9** (its data have been V9 since 10.3.6; only the label still
  said V8).

## 10.4.6

**AUTO DYN for libraries normalised by loudness, the Samples menu back, the velocity in SHOW BY MIDI.**

- **AUTO DYN follows the Samples setting** (next to AUTO LAYERS): Normalised = the layers placed by their timbre,
  Not normalised = by their levels. On **auto** it now also recognises a library normalised by loudness (layers of A4
  less than 12 dB apart), whose layers were all piled at the top; libraries with few layers are often placed more
  precisely too.
- SAMPLER EDIT: the **Samples** menu (auto / Normalised / Not normalised) is back, next to AUTO LAYERS; the reference
  menu shows "Grand B" in full again.
- SAMPLER EDIT: with **SHOW BY MIDI**, the velocity you play is shown next to the number of layers.

## 10.4.4

**AUTO DYN: smooth and light on large libraries.**

- **AUTO DYN reads only the beginning of each sample** — what it listens to — instead of the whole file. On a library
  with many velocity layers it no longer goes through gigabytes of memory: the progress bar moves smoothly, and the
  piano plays cleanly afterwards without restarting PianoToLife.
- **SAMPLER EDIT is faster on large sets**: the timbre of the layers (SOFT / HARD TIMBRE, the coloured layer
  boundaries) is computed much faster when the set changes.

## 10.4.3

**AUTO DYN fixed on Windows, CLEAR ALL, SHOW BY MIDI.**

- **AUTO DYN no longer crashes on Windows** (standalone and VST3): it now works on large libraries too.
- SAMPLER EDIT: **CLEAR ALL** (left of DELETE) empties the whole set — every key, every microphone — after a warning
  that gives the number of samples. UNDO brings it back; your files are not touched.
- SAMPLER EDIT: **SELECT BY MIDI is now SHOW BY MIDI**. The key you play is shown in the side panel, with a red line
  in the zone that sounded, but **the selection no longer changes**. ALIGN ATTACKS, BALANCE, FIX STEPS and AUTO
  RELEASE work on the zones you selected, or on every key when nothing is selected (click an empty part of the grid
  to clear a selection). AUTO DYN always works on every key.

## 10.4.2

**Two EQs, a metronome, MIDI playlists, PANIC and a richer Compact view.**

- **EQ1 / EQ2** — click **EQ** under REVERB: **EQ1** works before COMP and REVERB (the tone of the piano), **EQ2** after
  them, before the Ceiling (to hear your **headphones flat**). Draw on the curve (double-click = a point, drag =
  frequency / gain, mouse wheel = Q, right-click = remove), PREAMP, RESET — or **LOAD** a headphone preset: a
  `ParametricEQ.txt` from AutoEq (oratory1990 measurements) or an Equalizer APO file. Kept in the preset and the session.
- **METRO** (standalone): 30–360 BPM with TAP, every usual bar (1/1 … 12/8) with accents, wood or beep, volume and a
  count-in. Heard only — never in a bounce. With the metronome on, REC starts on a bar and the MIDI file carries the
  tempo and time signature, so the take sits on the grid of a DAW.
- **MIDI playlists**: LOAD MIDI takes several files, a folder or an **.m3u** list; previous / next, the pieces follow
  one another, loop, save the list.
- **PANIC** (next to Silent Key): stops everything that sounds — stuck notes, resonance, sampler, room, player,
  metronome — and sends All Notes Off / All Sound Off to the hosted piano.
- **Compact view**: now with the MIDI player and METRO, the chord, a lit and clickable keyboard, TRUE PEAK and LUFS.
- The keyboard of DAMPER MECHANICS is taller, with the proportions of a real keyboard.
- SAMPLER EDIT: the number of layers of the key is shown; **RECAL A4 is now called AUTO DYN**.

## 10.4.0

**See what you play: the chord name and a lit keyboard.**

- **The chord you play**, in large letters left of BODY (DAMPER MECHANICS): the keys held and the notes the pedals
  keep ringing. Only chord names (C, Am7, Cmaj7/E, G13…), never a list of notes. A chord held in the left hand stays
  shown under a right-hand melody, and is completed when the melody adds to it. Read from MIDI: no CPU cost.
- **An 88-key keyboard** under the strings lights up with them; its colour follows the velocity (pale = soft, full
  orange = loud), paler for the notes kept by the pedal. **Click it to play** — lower on the key = louder, drag for a
  glissando — in HOST and SAMPLER, through the same path as your keyboard (MIDI Monitor, ENGINE MIDI REC).
- The dampers sit a little higher to make room.
- **EDIT at 90 % / 80 %**: the window is now scaled as a whole; no more cut buttons.

## 10.3.8

**SAMPLER EDIT: more libraries mapped right, a handier sample list.**

- **The sample list** (side panel): click a sample to select it (highlighted); leave the mouse on it to see its
  information (file, audio format, key, velocities, gain, level, brightness, tuning, strike); **right-click to hear it
  alone** (right-click again = stop; it works in the grid too). A long list scrolls (mouse wheel, ▲ / ▼) and follows
  the selection.
- **In EDIT you hear the microphone you are editing**, alone and neutral (0 dB, centred, full width, no delay, no L↔R,
  BODY at 0), whatever the MIX. Back to the main window, the MIX drives the microphones again.
- **AUTO LAYERS: Samples auto / Normalised / Not normalised.** A library that keeps its dynamics is now ordered and
  placed by the **levels** of its layers: its brightness can mislead (the softest layers carry more hammer and
  mechanical noise and measure "brighter" than a mezzo forte). Normalised libraries are still placed by brightness.
  Auto decides key by key (layers more than 12 dB apart = not normalised).
- **AUTO NAME reads more file names:** a velocity right after the note (`Piano-A2-40`, `NP60-103`); a MIDI key glued
  after letters (`NP60`); a number that follows the loudness of the layers in either direction (a take or hammer-time
  number); names one or two octaves off for the whole library (A0 named `A-2`) are corrected on import. With AUTO LAYERS
  off, velocities ending at 127 are read as the top of each layer.
- **AUTO KEY:** very soft treble notes (C8, B7…) no longer land in the bass — up there the hammer noise outlasts the
  string; PianoToLife now also listens to their first 150 ms above 1.5 kHz.
- **Undamped Keys Above** is also in the EDIT key panel (the same setting as the main window). In SAMPLER, keys on
  release Auto above it have no damper, as on a real piano; moved by hand, the keys that cross it get AUTO RELEASE.
  Sets on release Auto: the keys above G6 (default) now ring without damper.

## 10.3.7

**MIDI monitoring and the MIDI player / recorder, redesigned: more consistent, simpler.**

- **The recorder writes what PianoToLife plays** (ENGINE MIDI REC, under Disable CC19, on by default): every Note Off
  carries the release as our engine reads it — the slow releases of an N1X, P-525 or VPC1 included (64 = a normal
  release, lower = slower) — with the velocity curve applied. All the aftertouch is kept (the N1 / N1X release and
  silent keys), so the files stay Disklavier / N1 compatible and replay the same in any DAW or piano. Off = the raw
  keyboard input, as before.
- **One rule:** Disable Aftertouch and Disable CC19 only keep these messages away from the hosted piano; PianoToLife's
  engine and the recorder always see them.
- **MIDI Monitor:** the Engine column also shows the aftertouch and CC19 the engine reads.
- **Simpler recording:** after REC, the take starts on your first note or pedal (no silence at the start; pedals
  already down are kept). Click REC again and the save window opens — no more SAVE MIDI button. PLAY plays the take
  at once, without LOAD MIDI. LOAD MIDI and the save open the same folder.

## 10.3.6

**Important fix — stereo phase.** BALANCE (the key gains of the sample mapping) and the brightness used by SOFT /
HARD TIMBRE, FIX STEPS and AUTO KEY were measured on L + R. With two spaced microphones a key can be out of phase
between the channels: it lost several dB and some partials in that sum, so BALANCE boosted it too much (one key: +6 dB, too loud
by ear). **Every analysis is now made in stereo**, channel by channel. Sets made before are
measured again in the background when they are opened (SAVE SET keeps it, then it is never done again).

**Piano Model capture in stereo, new default model.** The capture of a Piano Model (.srpiano), in HOST and SAMPLER,
now looks for the partials of every note in both channels: the partials out of phase between the microphones are no
longer lost. Capture again the pianos recorded with spaced microphones. The built-in model (concert grand) was
captured again this way (70 more partials, mostly in the bass), at the same resonance level as before.

**Kontakt .ncw samples** (SAMPLER, EDIT): drop the `.ncw` files of a Kontakt library (not encrypted) like WAV files;
they are rewritten as WAV or FLAC when the set is saved. Use only libraries whose licence allows it; encrypted
libraries are not read.

**Drop a whole folder** in EDIT: its samples and those of its sub-folders are imported, without the files whose name
says they are not a pedal-up note (releases, noises, pedal down, una corda) — PianoToLife models those itself.
**Round robins** in the names (`rr2`, `seq2`, or `..._Dyn1_..._21_02`) are left out after the first: REP gives every
strike its own variation. A key written `109` is read as C8.

**L↔R** in MIX: mirrors the stereo image of a microphone (the pianist's or the audience's view).

Also: no more spinning wheel when switching from HOST to SAMPLER with a set made before 10.3.5.

## 10.3.4

**Colour between velocities, much improved** (SAMPLER). SOFT TIMBRE and HARD TIMBRE now follow the colour of the
reference piano (Grand D, Grand B or Upright), measured on every key at every velocity: from the velocity a sample was
recorded at to the velocity you play, the strike gets darker or brighter as the reference does — about twice as much
in the 4–8 kHz range as in 2–4 kHz, up to +18 dB. Even a set with only 3 velocity layers now sounds like a real strike
at every velocity in between, and the layer boundaries disappear.

**REP — Real piano repetition** (below CAL: Off / Grand D / Grand B / Upright). On a real piano no two strikes sound
exactly alike; a sampled piano replays the same recording every time — the "machine-gun" effect of repeated notes.
The old cure of sample libraries is **round robin**: several recordings of every note at every velocity, played in
turn — heavy, and rarely complete. REP simulates the repetition of a real piano instead, with the strike-to-strike
differences measured on the reference. In SAMPLER, each strike gets its own small differences of level, brightness,
decay and attack, a tiny detune in the bass, and a key struck again while it still sounds builds up naturally:
**large round-robin sample sets are no longer needed**. In HOST, only the velocity varies slightly (never out of its
velocity layer). Off by default; saved in presets and sessions (older ones open with REP Off).

**Piano Model capture in minutes in SAMPLER.** Capture now reads your samples directly, offline, at the centres of
your layers: a few minutes instead of a real-time recording. A window lets you tick the microphones of the model
(MIC 1 by default; close microphones are recommended — the room microphones put the hall into the string decays).

## 10.3.2

**BALANCE: an even volume from one key to the next** (SAMPLER, EDIT). A piano sampled by hand is never struck with
exactly the same force on every key, so some notes stick out. BALANCE measures every key at velocity 127 and brings
it onto a smooth curve with the key's gain (at most 6 dB), all its layers following: **Smooth** keeps your
recording's own balance from bass to treble and only removes the jumps; **Grand D**, **Grand B** and **Upright**
follow the bass-to-treble balance of a reference piano. Velocity ranges, layer gains and dynamics are not touched;
one UNDO.

**User manuals, in English and French.** A general manual (how the modelling works in HOST and SAMPLER, and why the
sampler only needs pedal-up samples) and a sampler manual (from a folder of samples to a playable piano, every
button explained): [User Manual](USER_MANUAL.md) · [Manuel d'utilisation](MANUEL.md) ·
[Sampler Manual](SAMPLER_MANUAL.md) · [Manuel du sampler](MANUEL_SAMPLER.md).

## 10.3.1

**Clearer release (Note Off) handling, one chain for every keyboard.** How fast you let a key come up now goes
through a single, visible path. Two settings shape it for all keyboards that send a release: **Keyboard Note-Off
Floor** (1 to 16, the value of your slowest release, so a very slow release can never ring on endlessly) and the
**Keyboard Note-Off Curve**. The old Note-Off Velocity Curve is gone: no more two curves stacked on each other. PianoToLife's engine works internally on a 0 to 64 scale (64 = a normal release), whatever your keyboard sends
(0 to 127): following the MIDI rule, 64 and above is a normal release, lower values are slower releases.

**Choose what the hosted piano receives.** The new **Note-Off to Host** menu separates the release velocity used by
PianoToLife's own engine from the one sent to your piano: **Var** (the same value for both), **64** (always a normal
release: PianoToLife alone handles slow releases, no double treatment), **127**, or **Raw** (exactly what your keyboard
sent). PianoToLife's engine always uses the shaped value.

**Yamaha N1X, P-525 and other release-sensitive keyboards.** Keyboards that measure the release through aftertouch
(N1X and similar Yamaha hybrids) or through their own timing (P-525), as well as keyboards that send a real Note-Off
velocity (Release Velocity 1-127, Kawai VPC1), all go through the same Floor and Curve.

**MIDI Monitor in three columns.** On the same line: what your **Keyboard** sends, the release velocity PianoToLife's
**Engine** reads (with the measured release time on an N1X or P-525), and what goes to the **Host**. Any difference
is highlighted, and the export uses the three columns too.

Your keyboard has its own way of sending releases? Please contact me with an explanation of the MIDI it sends (a MIDI
Monitor export is perfect), and I will look at supporting it.

## 10.3.0

**A much stronger streaming engine for large pianos.** The sampler now reads its samples from the disk with several
threads, and every voice reads its own file in order (no more jumping back and forth when several notes play the same
FLAC sample). On the same heavy test (sustain pedal down, notes everywhere), the busiest disk thread went from 90 % to
20 % of its time: far more headroom for deep libraries, slower disks and dense playing.

**Fast loading, even for huge sets.** The beginnings of the samples are read by several cores at once, and a hidden
slowdown that grew very fast with the number of samples is gone: a 5,192-sample piano (87 GB of WAV, 7 GB once in
FLAC) that froze the window for minutes now loads quickly, with a progress bar.

**Cleaner voice management.** When the polyphony is reached, the quietest voice no longer cuts off with a click: it
fades out in 8 ms while the new note takes a spare voice.

**Missing samples handled.** When a session or the last state points to a piano whose samples were deleted, moved,
or are on a disk that is not connected, a clear window asks to LOCATE them or to FORGET that piano (it is then no
longer asked about).

**Progress bars everywhere.** Importing, SAVE SET (encoding, then writing), loading a set or a session, ALIGN ATTACKS,
RECAL A4 and a new Preload in MIX all show a clear progress bar, in EDIT and on the main window.

## 10.2.0

**Import your .sfz and Decent Sampler (.dspreset) pianos.** Drop the file in EDIT: its mapping is taken as written
(keys, key ranges, velocity layers, level, tuning, start) on the displayed microphone. What PianoToLife models itself
is left out: release samples, pedal-down samples, pedal noises and round robins. A Decent Sampler piano with several
microphone groups goes to MIC 1, MIC 2... in order. WAV, AIFF and FLAC samples can still be dropped as before.

**It repairs what the library got wrong.** Many free libraries are badly programmed. PianoToLife now detects a mapping
written one octave off from the sound of the samples and moves it back, plays strikes that come up to 1.5 s late on time
after ALIGN ATTACKS, and switches FADE IN on for samples whose start was cut inside the sound.

**FLAC in your sample files** (FLAC switch in EDIT): the samples of a set are stored without any loss, identical to the
bit, and piano samples shrink a lot (one 11 GB set became 1 GB). Less to read from the disk, no added latency. Samples
above 48 kHz are converted to 44.1 / 48 kHz (a piano has nothing useful above 20 kHz).

Also: a progress bar while importing (click the status line to stop; nothing changes before the end), large libraries
no longer fill the memory while they are analysed, and RECAL A4 works when A4 has no sample of its own.

## 10.1.9

**Interface fixes, mainly for second screens.** The hosted piano's window, MIX, the MIDI monitor and every dialog now
stay on PianoToLife's screen. They could end up on another screen (a virtual or switched-off display) and seem lost,
and a hidden dialog could block the whole interface. They now come back on their own when a screen is added or removed.

**MIX window (SAMPLER):** the microphone names, ON / OFF and the streaming and voice settings are always shown, presets
from earlier versions included; an off microphone reads OFF. New defaults: SSD, Preload Auto, cache 128 MB, 256 voices.

## 10.1.8

**Piano Models at the same resonance level.** A captured Piano Model (.srpiano) was levelled on the piano's loudest
strike, so a piano with sharp attacks got a weaker resonance and had to be compensated by hand. Now every model is
matched to the same resonance level when it is loaded, your existing captures included (the gain is shown after the
model's name). Each piano keeps its own character: its balance between bass and middle and its decay times.

**LEVEL TEST** (next to Capture): plays A0, C2, C4, C6 and C8 at velocity 127 and tells you the loudest strike and
whether the piano clips, before a capture or a concert. The capture's saturation warning now reports real clipping only.

**BODY on the main window, for HOST too** (left of the SOFT pedal): the perceived size of the piano, now also on a
hosted piano, with no latency.

Also: stereo meters per microphone in MIX, the limiter's meter (LIM) under CEILING, **FADE IN** option in EDIT (a 1 ms
fade at the start of every sample), with AUTO LAYERS off the velocity ranges written in the file names (`033-064`)
are applied exactly, and on Windows a preset double-clicked while PianoToLife is open goes to the open window.

## 10.1.6

**A piano is now two files: its preset and its samples.** A `[SAMP]` preset carries its mapping and its resonance
model; only the samples (`.wptl`) stay apart. Double-click a preset (standalone) or drop it on the PianoToLife window
(plug-in too): it loads at once and joins your preset list. Its `.wptl` is found beside it, in your library or where it
was; if not, PianoToLife asks where it is (as Kontakt does) and remembers it. Presets are also saved beside their
`.wptl`, so a piano's folder is complete to move or to send.

**AUTO KEY:** the extreme treble of far microphones is now placed right (soft F#7..C8 used to land octaves low), and
note names in small letters are read (`pp_f#7`, `c8`). Tip: put the note in the file name as a separate word (`C4`,
`F#7`, `Bb3`, `f#7` or `060`) and every sample lands on its key, with or without AUTO KEY.

Also: **Delete password** in EDIT > PASSWORD, and **pianos for sale**: a sample set can be protected and opened only
with a licence in the buyer's name (contact me if you publish sampled pianos).

## 10.1.5

**ALIGN ATTACKS now aligns every microphone.** Each sample of each microphone starts 3 ms before its own strike.
Badly cut libraries (strikes up to 15 ms late, microphones cut separately) now play tight and in phase: no more clicks
on the distant microphones, steady timing across the velocity layers. Run ALIGN ATTACKS again on your sets to get it.

Also: RENAME and SAVE use the name of the set's file (no more "My piano").

## 10.1.4

**Important fix — repeated notes in SAMPLER mode**, keys up and under the sustain pedal: a new strike no longer cuts
the previous one; it goes on, a little lower, as on a real piano (up to 4 voices per key, "Per key" in MIX).

Also: **AUTO NAME** reads more naming styles (see *Naming your samples*), **RENAME** of a set in EDIT, and a red
**velocity line** with SELECT BY MIDI.

## 10.1.2

**This update is mainly for the SAMPLER.** Its automatic functions were made much stronger, above all for **misleading, normalised sample libraries** — where every layer was raised to the same peak, so that an ff can measure quieter than a pp. PianoToLife no longer trusts the levels of such samples: it **looks at each strike's attack and brightness** (its timbre) to know how hard it was played, then rebuilds the real dynamics. HOST mode is unchanged.

- **AUTO KEY** is now right in the extreme treble too (a soft, strongly stretched C8 / A#7 used to land two octaves low).
- **RECAL A4 understands normalised samples**: it reads the attack and brightness of each layer instead of its level, places the layers by their timbre and rebuilds the real levels (see below).
- **AUTO NAME** (on by default): when the file names carry the dynamics (pp, p, mp, mf, f, ff...), they set the order of the layers — no more inverted layers when two dynamics sound alike (an f as bright as its ff). Switching it on puts every key back in order at once.
- **COLOR of SOFT / HARD TIMBRE** now acts on every note: up to a strike 24 velocities softer (more felted) or brighter, even at a layer's own velocity.
- **NEW**: start an empty set in one click (no sample, no password).
- **SAVE AS VARIANT**: several sets (.ptlset) on the same protected samples (.wptl), without copying them.
- **STRETCH**: a sample can also play the keys around it (transposed) — **FILL GAPS** completes a library sampled every 2 or 3 notes in one click; by hand, Cmd / Ctrl + drag.

### Auto-mapping that copes with real-world libraries
Mapping a sampled piano by hand takes days. PianoToLife does it in minutes, by **listening** to your samples rather than trusting their names or levels:
- **AUTO KEY** finds each sample's key from its sound — down to the stretched, fast-decaying top octave (a soft C8 tuned +70 cents is still a C8), whatever the file names say.
- **AUTO LAYERS** and **RECAL A4** place the velocity layers on the dynamics of a real grand: RECAL listens to A4, puts every layer where its loudness belongs, levels it, then sets every key the same way.
- **Normalised libraries are handled**: when every layer was normalised to the same peak (the real loudness is gone — an ff can even measure quieter than a pp), PianoToLife notices it and stops trusting the levels: it reads the **attack and the brightness** of each strike, places the layers by that timbre and rebuilds their real levels from the reference curve.
- **SOFT TIMBRE / HARD TIMBRE** and **FIX STEPS** then join the layers so smoothly that the boundary map turns green: a 3- to 6-layer library plays like a deeply sampled piano.

## 10.1.0 — the built-in sampler

PianoToLife can now **play your own piano samples**, without a hosted piano. Switch **HOST / SAMPLER** at the top of the window: in SAMPLER, the hosted piano is set aside and PianoToLife's own sampler plays, with all of PianoToLife's engines on it (sympathetic resonance, release, una corda, pedals).

- **Your samples, a few clicks**: load your WAV / AIFF samples in **EDIT** (Kontakt-style key / velocity map). **AUTO KEY** finds each sample's note, **AUTO LAYERS** builds the velocity layers, **RECAL A4** measures the tuning and the loudness of your layers by listening to them. Fine edits per key: tune, gain, low-pass, envelope; **SELECT BY MIDI**, **UNDO / REDO**.
- **Smooth dynamics even with few layers**: **SOFT TIMBRE** gives the notes softer than a layer the spectrum of a softer strike, **HARD TIMBRE** (option) brightens the strikes above it. A map shows the step at every layer boundary (green / orange / red) and **FIX STEPS** evens it out, smoothed between neighbouring keys (one UNDO). A 3-layer Steinway B now plays like a deeply sampled piano.
- **Attacks aligned (ALIGN ATTACKS)**: after the mapping, one click finds the strike in every sample and makes every strike of the whole keyboard come 3 ms after the key is played, whatever the layer — no more flutter when the dynamics change, no flam on repeated notes. Every microphone is aligned on its own strike too (10.1.5): in phase, no clicks; the files are not changed; one UNDO.
- **COLOR of SOFT TIMBRE and HARD TIMBRE**: how much darker the soft strikes and how much brighter the loud ones, for the whole set (-100 % to +100 %, 0 = as measured).
- **A real piano release**: **AUTO RELEASE** sets each key's damper time by register; the release velocity counts (a slow key release lands the damper later and softer); keys without dampers ring on.
- **A native half pedal**: under a half pedal the released notes are damped by the samples themselves, continuously, with the two-part decay of a real damper (fast part + long residue); re-pedalling keeps the level reached.
- **A native una corda**: each voice keeps the velocity played and gets the una corda measured on the real una corda samples of a concert grand (level and partials, per register and velocity), plus the halo of the string not struck.
- **Sustain: Progressive / Switch**: for keyboards whose pedal should act as on / off (Switch: 64 and above = down). Progressive (the half pedal) stays the default. SAMPLER always uses Host Sustain and Una Corda Simu (both greyed there; your HOST choices are kept). Sostenuto works.
- **Large sets stream from the disk** (DFD): only the beginning of each sample stays in memory. Choose the preload, the cache and the polyphony (60…256, Max 512) in **MIX**; a disk test tells you if your drive is fast enough.
- **Microphones**: **MIX** mixes up to 5 microphone positions (level, pan, width, delay, meters); a microphone switched off is not loaded.
- **BODY** (main window, left of SOFT; was in MIX before 10.1.7): the perceived size of the piano — every note's own fundamental raised or lowered, fully in the bass and the middle, fading out in the treble.
- **TRUE PEAK** (MIX): per microphone and for all 5 together, 4 x oversampled; red as soon as it clipped, until you reset it.
- **Protected sets**: every save hides the samples in an encrypted container (`.wptl`), rewritten only when samples change. A password protects **EDIT**, never playing. A set saved on Mac opens on Windows and back.
- **Presets**: SAMPLER presets are marked `[SAMP]` and kept in `Presets/Sampler`; the preset list follows the mode.
- **Tuning**: SR Transpose, SR Fine Pitch and SR A4 Tuning play on the sampler; the A4 measured by RECAL is sent to SR A4 Tuning, so 440 Hz plays the set as recorded.

HOST mode is unchanged: everything from 9.5.3 is there.

## 9.5.3

<table>
<tr><td>🎯 <b>Automatic velocity calibration</b></td><td>In the Velocity panel, click <b>ANALYSE</b>: PianoToLife plays A4 to your piano at the 127 velocities (about 1 min 20 s), finds its real layers and their levels, then proposes a velocity curve calibrated for <i>your</i> piano (<b>Apply</b> / <b>Keep my curve</b>). The CAL button is gone. Before ANALYSE, set the piano's own velocity curve to <b>linear</b> and its dynamics to <b>100 %</b>.</td></tr>
<tr><td>🎹 <b>The dynamics of a real piano</b></td><td>Choose the curve in the list: <b>Even</b> (each velocity the same step louder), <b>Grand D</b> (concert grand, Steinway D type), <b>Grand B</b> (grand, Steinway B type) or <b>Upright</b> (Yamaha U4 type). These come from the loudness of A4 measured on real piano models, stretched onto your piano's own range from softest to loudest; no real layer is skipped. Choosing a curve applies it at once. Many VST pianos are played with a much wider range than a real piano has (ppp that no real piano makes): the calibration brings back a natural touch.</td></tr>
<tr><td>🎛 <b>CURVE adapts it to your keyboard</b></td><td>The CURVE knob no longer replaces the curve: it bends what you play before it. Right = louder with less effort (heavy keyboard), left = you must play harder (light keyboard). The calibrated or hand-drawn points stay; the preview shows the points (dim line) and what really plays (bright line). Older sessions open with the same touch.</td></tr>
<tr><td>⚠️ <b>Clear warnings</b></td><td>If the piano varies or blends its samples (Smear, round robin, humanize, velocity or timbre variation), or if too many layers are found, PianoToLife tells you what to switch off instead of calibrating wrongly.</td></tr>
<tr><td>🛡 <b>Anti-crash on preset loading</b></td><td>When a hosted VST3 / AU could not load its preset or settings (missing or corrupted files, e.g. Kontakt 7), previous versions could crash, and crash again on every relaunch. Now the piano shows its own warning and PianoToLife goes on loading.</td></tr>
</table>

## 9.5.2

<table>
<tr><td>🎚 <b>CAL: a velocity curve made for your piano</b></td><td>In the Velocity panel, click <b>ANALYSE</b> (the layer detector, formerly LAYERS), then <b>CAL</b>: PianoToLife writes a velocity curve with even loudness steps, from the softest to the loudest sound of <i>your</i> piano, without skipping any of its real layers. On our reference piano it matches the curve we had tuned by ear for hours. CAL stays greyed out until the layers of the hosted piano are known.</td></tr>
<tr><td>📊 <b>Your piano's layers on the curve</b></td><td>The real velocity layers are drawn on the left of the velocity curve, with light lines across. A layer your curve never reaches turns <b>orange</b>, and the tooltip lists them.</td></tr>
<tr><td>🎙 <b>Faster, cleaner capture (about 35 min)</b></td><td>The capture now starts by finding the piano's real layers on A4, then strikes each velocity in the middle of a layer, never in a crossfade. Held notes stop as soon as nothing more can be measured (the treble no longer waits 20 s): about 35 minutes instead of 45, same model. Before capturing, set the piano's own <b>velocity curve to linear</b>.</td></tr>
<tr><td>🎹 <b>New built-in concert grand model (V8)</b></td><td>Captured again with the piano's velocity curve linear: 60 layers found on A4, 1730 partials.</td></tr>
<tr><td>🦶 <b>Pedal: Host Sustain (strict)</b></td><td>For scripted libraries that ignore a softer restrike of a note they still hold: every restrike first releases the previous one, and a softer restrike starts at the level the previous note still had, so the sound never drops. To our ears, such libraries sound even better this way than with its own pedal (Pass-through).</td></tr>
<tr><td>🔄 <b>Changing pedal mode = pedals up</b></td><td>Switching between Pass-through and Host Sustain, or between una corda BP and Simu, now lifts the pedals for everyone (the piano and PianoToLife) until you move the pedal again. No more notes left hanging or a pedal stuck down after a switch.</td></tr>
<tr><td>🚨 <b>"HOSTED PIANO CLIPPING!"</b></td><td>If the hosted piano itself clips (its own output reaches 0 dBFS or is flattened), PianoToLife shows it in red in place of TRUE PEAK MAX: lower the volume in the piano, then raise the level in PianoToLife if needed.</td></tr>
<tr><td>🖥 <b>Standalone: safer audio</b></td><td>On first launch the buffer is never under 64 samples, the sample rate is never under 44.1 kHz, and if the audio device stalls (after a CPU overload in another application, sleep or a sample-rate change), PianoToLife reopens it by itself within about 2 s.</td></tr>
</table>

## 9.5.0

<table>
<tr><td>🎹 <b>Una corda for every piano</b></td><td>A new <b>Una Corda</b> selector next to the pedal mode. <b>BP</b> (default) sends the soft pedal (CC67) to your piano, as before: use it if your piano has its own una corda samples. <b>Simu</b>: PianoToLife makes the una corda itself, for any piano. Each note struck with the soft pedal is played at the velocity that gives <i>this</i> piano the softer, rounder sound of a una corda (measured on real una corda recordings, then adapted to each piano from its model). PianoToLife also adds the soft halo of a real grand: with the soft pedal, the hammer strikes one string less, and that free string rings in sympathy with the others. Your velocity curve still applies: the una corda velocity is computed after it.</td></tr>
<tr><td>🎚 <b>Layer detector</b></td><td>In the Velocity panel, choose a note and click <b>ANALYSE</b> (LAYERS in 9.5.0): PianoToLife plays it at the 127 velocities (about 1 min 20 s) and finds your piano's real velocity layers, whatever their volume. Useful to shape your velocity curve. The result is shown in the tooltip; <b>EXPORT</b> saves it as a text file. Before running, switch off in the piano anything that varies or blends the samples (smear, progressive velocity, key noise, resonance, reverb).</td></tr>
<tr><td>🎙 <b>A richer capture</b></td><td>The capture now also records short strikes at 8 velocities (about 35 minutes in total since 9.5.2, done once), warns you if anything clipped, and cleans the model automatically. These strikes adapt the una corda to your piano. Models captured before still work (they use a general una corda). New built-in concert grand model.</td></tr>
<tr><td>📁 <b>Remembered folders</b></td><td>Load MIDI, Save MIDI and Bounce open the last folder you used.</td></tr>
</table>

## 9.4.7

<table>
<tr><td>🎹 <b>Velocity by points</b></td><td>The velocity curve is now a line of points you can drag (double-click to add or remove a point). The CURVE knob quickly writes a smooth curve. COPY and PASTE exchange the curve as text, in a common text format, so you can reuse a curve made for your keyboard in other piano software, or share yours. Example:<br><code>Velocity = [0, 49, 66, 77, 85, 95, 102, 108, 114, 121, 127; 0, 9, 12, 19, 31, 51, 68, 88, 116, 127, 127]</code><br>The first list is the velocity you play, the second the velocity sent to the piano. Slope is gone: sessions that used Curve or Slope open with the same touch, as points.</td></tr>
<tr><td>🦶 <b>Cleaner damper lift</b></td><td>When you press the pedal, the freed strings now carry the sound of the dampers lifting, without the diffuse noise on top.</td></tr>
</table>

## 9.4.6

Some fixes and half pedal improvements.

## 9.4.4

<table>
<tr><td>🎵 <b>No more phantom staccato</b></td><td>In Host Sustain, a note struck again at the very moment the pedal comes up could be cut short, even with the key still held. Fixed.</td></tr>
<tr><td>🔔 <b>Ring follows the dampers</b></td><td>With fast dampers, the Ring of the undamped strings could ring on alone after the release and sound too bright. It now follows the damper speed; at the default setting nothing changes.</td></tr>
<tr><td>🪶 <b>Damper Damping stops at -40 %</b></td><td>Faster dampers don't exist on a real grand and could give a bright or rubbing release. Older sessions below -40 % open at -40 %. For a drier staccato, use <b>Release Decay</b>.</td></tr>
<tr><td>🎹 <b>Keyboard: Standard = the reference release</b></td><td>In Standard, every key release sounds like the calibrated normal release, whatever your keyboard sends; the Note-Off curves have no effect there and are greyed out. Before 9.4.2, keyboards sending high release values got a firmer, shorter release and low values a longer one; now all sound the same in Standard. To shorten or lengthen the release, use <b>Release Decay</b>; to play with your keyboard's real release speed, choose <b>Release Velocity 1-127</b> (or your keyboard's own mode) and shape it with the <b>Note-Off Velocity Curve</b>.</td></tr>
<tr><td>⌨️ <b>Release Velocity 1-127 and Key Noise</b></td><td>Very low release values, often sent by mistake on an ordinary release, are read as a slow release, never an endless one. The Key Noise now follows the Note-Off Velocity Curve too (a normal release sounds as before). The Keyboard Note-Off Curve is only active in the N1X and P-525 modes.</td></tr>
</table>

## 9.4.3

<table>
<tr><td>🎹 <b>Kawai VPC1 mode</b></td><td>For Kawai VPC1 owners. The VPC1 measures the key release, but never above about 100, and a slightly slow release easily sends 1 (sometimes 0): taken literally, ordinary releases ring on much too long. The new <b>Keyboard: Kawai VPC1</b> mode reads it so that normal releases sound like a normal damper and slow releases stay natural, never endless. If it does not suit your playing, adjust the <b>Note-Off Velocity Curve</b>, or go back to <b>Keyboard: Standard</b>.</td></tr>
<tr><td>🔌 <b>Standalone: MIDI reconnects by itself</b></td><td>After a short USB drop (heavy CPU load, another audio application), the MIDI keyboard could stay silent until the application was restarted. It now reopens on its own.</td></tr>
</table>

## 9.4.2

> **Capture a model of each piano you use.** The resonance now follows the exact partials of the model: with the model of another piano, many strings no longer match and the resonance gets poorer. Click **Capture** on each of your pianos (see "For a clean capture" below). **Models captured before 9.4.0 should be captured again**: the capture is much richer since 9.4.0. The built-in Steinway D-274 model is ready to use.

<table>
<tr><td>🎶 <b>A selective resonance</b></td><td>Each free string now answers only the partials of the notes that really match it, within about 1.5 Hz (a little more in the high treble), as on a real grand: a clearer sustain "harp", cleaner chords, and the small detunings between strings that make a real piano sound alive.</td></tr>
<tr><td>🎛 <b>Fullness and Shimmer</b></td><td>Two settings replace Coupling. <b>Fullness</b> (default 100 %): how much every free string answers on its lowest partials, the body and the bass fundamentals. <b>Shimmer</b> (default 25 %): how much the free strings answer on their upper partials, the brilliance of the harp; the bass strings get less of it. Inharmonicity is no longer needed and has been removed.</td></tr>
<tr><td>🎚 <b>Resonance Level recalibrated</b></td><td>3 dB lower at the same setting, matched to the real sustain of a concert grand library.</td></tr>
<tr><td>🎹 <b>Keyboard modes</b></td><td><b>Standard</b> (default) works with every keyboard: a key release always sounds like a normal release. Choose <b>Release Velocity 1-127</b> if your keyboard sends real release velocities or behaves in its own way. N1X and P-525 unchanged. A keyboard that still behaves differently? Please tell us.</td></tr>
<tr><td>🐞 <b>No more long release tails</b></td><td>Keyboards that send a release velocity of 0 no longer make some harmonics ring for seconds after short notes.</td></tr>
<tr><td>⚙️ <b>New defaults</b></td><td>Sessions and presets saved with earlier versions open with Harmonic Balance 25 %, Fullness 100 % and Shimmer 25 %.</td></tr>
</table>

## 9.4.0

> **The capture is much richer since 9.4.0**: up to 255 partials per note instead of 48, so the bass strings keep the high harmonics that make the bright "harp" of a real sustain. Models captured before 9.4.0 still work, but capture again to get the new sound.
>
> **For a clean capture**, set up the hosted piano before clicking **Capture**:
> - its output **as loud as possible without clipping** (no red on its meters);
> - **no reverb, no compression, no EQ or other effect** in the piano;
> - **everything switched off in the piano that is not the plain note**: release samples, sustain / pedal resonance, sympathetic / string resonance, key and pedal noises;
> - its **velocity curve set to linear** (no smear or progressive velocity), so the layers found are the piano's real ones (since 9.5.2).
> - Preferably the **close microphones**: room microphones put the hall into the model. If you play with hall microphones, use PianoToLife's **Ambience** (next to Resonance and Release) to put the hall back.

<table>
<tr><td>🎶 <b>A truer sustain "harp"</b></td><td>On a real grand, most of the sustain shimmer comes from the high harmonics of the bass strings. The new capture and model bring them in at their real level: a brighter, calmer sustain. New built-in Steinway D-274 model (1487 partials).</td></tr>
<tr><td>🎛 <b>Harmonic Balance</b></td><td>Harmonic Balance 0-50 %, default 25 % (tuned by ear against the real sustain). Stereo Phase removed. (Coupling, added in 9.4.0, is replaced by Fullness and Shimmer in 9.4.2.)</td></tr>
<tr><td>🎹 <b>A cleaner bass release</b></td><td>Release Weights now 100 % by default (the colour as measured): the weak upper harmonics of the bass no longer stand out after the key release, and the Ring of the undamped strings fades out below E4, as on the reference library. Older sessions open at 100 %.</td></tr>
<tr><td>🦶 <b>Pedal Release Time</b></td><td>Letting the pedal go at once no longer stops the strings abruptly: the dampers land as if the pedal took 80 ms (adjustable 30-200 ms). Slower releases and key releases unchanged. Progressive Dampers is now on for every session.</td></tr>
<tr><td>🎹 <b>A fuller release</b></td><td>The release added after the key release is 6.5 dB stronger, with the register balance measured on a concert grand library: strongest in the low bass (up to 18 dB more from A0 to C1, less and less up to E2). Release Level keeps its Default.</td></tr>
<tr><td>🎸 <b>A truer bass release</b></td><td>Below C3 the release continues up to 48 harmonics (bright wound-string colour up to 1.3-2 kHz) and dies away like a real damper. C3 and above unchanged.</td></tr>
<tr><td>🏛️ <b>Ambience closer to the piano's own room</b></td><td>Measured against the room in a concert grand library's release samples: shorter in the middle range (2.2 s instead of 2.9 s) and much less wide, nearly mono in the low bass. Its Default is now 9 dB higher, matched by ear to that library's own release room (older sessions open at the new Default).</td></tr>
<tr><td>🔉 <b>Pedal Noise</b></td><td>Optimisations.</td></tr>
<tr><td>🚪 <b>Room choice for Ambience</b></td><td>Next to the Ambience slider: Small, Medium, Default or Hall, same level. The room now surrounds everything PianoToLife adds, noises included; only your piano's own samples stay out.</td></tr>
<tr><td>🎹 <b>The felt plateau</b></td><td>When the damper falls, the string keeps its level for 20-40 ms while the felt settles, then dies away; a slow key release holds it longer. PianoToLife adds this plateau to your piano's notes, on their own harmonics, only adding sound.</td></tr>
<tr><td>🔔 <b>A more natural Ring</b></td><td>After the key release, Ring now mostly makes the undamped top strings sound through their matching harmonics; the beating copies that dominated it below F4 are gone.</td></tr>
<tr><td>📟 <b>Sample rate and buffer at a glance</b></td><td>In the standalone, under the title: the sample rate and buffer the audio really runs at; red with a warning below 44.1 kHz.</td></tr>
<tr><td>🔊 <b>The standalone follows your sound card</b></td><td>At every launch it uses the sample rate your card is running at, not the one saved from the last session; your card, buffer and outputs are still remembered.</td></tr>
</table>

## 9.2.0

Listen to what PianoToLife adds, and more lifelike felts and pedal, rebuilt from measurements case by case.

<table>
<tr><td>🎧 <b>Full Piano = Piano Only + Half/rel/catch Pedal + Symp Res + Release + Noises + Ambience</b></td><td>A listening selector at the top: light one or several parts to hear only them (they add up; none lit = the full piano). Comp, Reverb and Ceiling stay on; no latency. The selection is kept in the preset and the session - e.g. one DAW track per group of parts.</td></tr>
<tr><td>🪶 <b>Felt-Contact (formerly Damper Noise)</b></td><td>The felt touching a string that still vibrates: made from the note's own partials, it now beats gently against the string instead of sounding like a second strike, follows your release speed, and starts as soon as the pedal's dampers first touch the strings (half-pedal too).</td></tr>
<tr><td>🦶 <b>Pedal Noise</b></td><td>A deeper wooden thump, dampers lifting and landing at the right point of the pedal travel, the mechanism's natural delay, a softer slow pedal, and mostly the bass strings ringing after the pedal, as on a real grand.</td></tr>
<tr><td>🏛 <b>Ambience follows Release Level</b></td><td>Release Level off: no end of note in the Ambience. Notes caught by the pedal and strings carried on in half-pedal now go into the Ambience too.</td></tr>
</table>

At the same setting, Pedal Noise and Felt-Contact are louder and fuller than before; everything else opens with the same sound.

## 9.1.8

The idea of 9.1.8: make the **release** clear. On a real piano, the release is part of the resonance: when a
damper lands, the string and its harmonics die away with the rest of the instrument. PianoToLife now shows it
that way, and the choice is simple: your piano's own release, PianoToLife's release (recommended), or a blend
of both.

<table>
<tr><td>🎚 <b>Three levels, side by side</b></td><td><b>Resonance Level</b>, <b>Release Level</b> (formerly Release Noise) and <b>Ambience</b> now sit together at the top, with a bracket showing that the Ambience is the room around both the resonance and the release. The Compact view shows all three.</td></tr>
<tr><td>🔘 <b>Release Level on / off</b></td><td>On by default. Turn it off if you prefer your piano's own release samples; keep it on (recommended) to get the release from the real partials of each string, or lower your piano's release and blend the two.</td></tr>
<tr><td>🎯 <b>"Default" instead of 0</b></td><td>The three levels are in dB around <b>Default</b> (our reference setting, tuned by ear), in the middle of each slider: +3 dB, −6 dB… or Off. In the drawer, every setting reads <b>Default</b> at its default value. Double-click (or Delete) to go back.</td></tr>
</table>

## 9.1.7

<table>
<tr><td>🎹 <b>Every damped string, up to your piano's last damper</b></td><td>Sustain Free To and Max Free Strings now follow <b>Undamped Keys Above</b>: at their maximum they read <b>All</b> and free every damped string, up to the last damper of your piano (Steinway D: G6, Shigeru Kawai: A#6...). Moving Undamped Keys Above sets them to All; you can still lower them.</td></tr>
<tr><td>🎼 <b>Bösendorfer Imperial</b></td><td>Sustain Free To now has two handles. Drag the left one below A0, down to C0, and the pedal also frees the 9 extra bass strings of an Imperial (C0 to G#0), made from the A0 of the resonance model. A subtle, richer bass halo.</td></tr>
<tr><td>🔍 <b>MIDI Monitor, side by side</b></td><td>What PianoToLife receives and what it sends to your piano are on the same line, with one scroll bar. Every difference is in amber: a changed value, a message sent later (with the reason), one added or not sent. The export uses the same two columns.</td></tr>
<tr><td>🎵 <b>Crisper staccato in Host Sustain</b></td><td>The short pedal-catch window (about 40 ms) is now only used during a pedal change, where a catch is likely. The rest of the time the Note Off reaches the piano at once, so a staccato played without the pedal is not lengthened.</td></tr>
</table>

## 9.1.6

<table>
<tr><td>🎹 <b>Yamaha hybrids: repeated notes</b></td><td>N1, N1X and P-525 repeat a note before the key is fully up, like a real grand. PianoToLife now follows it: the release velocity is measured on the key's last movement (a key that stops halfway no longer counts as a very slow release), and in Host Sustain a note struck again replaces the previous strike if at least as loud, or rings over it if softer.</td></tr>
<tr><td>🤫 <b>Disklavier / N1 silent key</b></td><td>Aftertouch 127 frees the string and aftertouch 0 lets the damper fall back, read directly as the keyboard sends them: no hidden note, no changed velocity. Tested on a real AvantGrand N1.</td></tr>
<tr><td>🔍 <b>MIDI Monitor export</b></td><td>Times in seconds, a resizable window and <b>Export...</b> to a text file, to see exactly what your keyboard sends and what reaches your piano.</td></tr>
<tr><td>✨ <b>And more</b></td><td>One key noise per release, the standalone MIDI player plays files exactly as recorded, Stop never leaves a note stuck.</td></tr>
</table>

## 9.1.4

<table>
<tr><td>🤫 <b>Silent Key list</b></td><td>Off, ≤ 1 (default), ≤ 2, ≤ 3, or <b>Disklavier / N1</b>: silent presses sent as aftertouch 127 (Yamaha AvantGrand N1, Disklavier XP) lift the damper so the string resonates, without playing a note. A real strike on a key held silently takes over smoothly.</td></tr>
<tr><td>🔍 <b>MIDI Monitor</b></td><td>See the MIDI received (<b>Before</b>) and the MIDI sent to your piano (<b>After</b>), side by side; silent keys in grey.</td></tr>
<tr><td>🪟 <b>Comfort</b></td><td><b>ALL DEFAULT</b> button, zoom remembered (90 % the first time), an <b>Auto open</b> check box to choose whether the piano's window opens by itself after loading, and Multicore Processing on by default.</td></tr>
</table>

## 9.1.2

<table>
<tr><td>🎨 <b>A new interface</b></td><td>Envelope, Timbre, Strings and Pedal &amp; Release fold away in one <b>Resonance drawer</b>; closed, it shows the strings and dampers of a grand piano with the resonance rising from them. Level &amp; Pitch and Pedal Noise stay in view.</td></tr>
<tr><td>🎯 <b>0 % = our setting</b></td><td>Every setting in the drawer reads <b>0 % at its default</b>, from −100 % to +100 %. Double-click (or Delete) to go back; the tooltip still shows the real value.</td></tr>
<tr><td>🔁 <b>Natural repeated notes</b></td><td>In Host Sustain, a softer strike under the pedal now rings over the previous one, as on a real piano: a soft repeat no longer cuts a loud note still sounding (most audible in the bass). A strike at least as loud replaces them.</td></tr>
<tr><td>♿ <b>Screen readers</b></td><td>Windows Narrator / NVDA and macOS VoiceOver: every control has a spoken name and help, Tab follows a logical order, and sliders can be moved from the keyboard.</td></tr>
<tr><td>🪶 <b>Damper Noise COLOR</b></td><td>New knob: darker or brighter felts, same level (Damper Noise is now Felt-Contact).</td></tr>
<tr><td>🪟 <b>Hosted piano window</b></td><td>Opens by itself when an instrument or a preset you chose has finished loading, centred on PianoToLife.</td></tr>
<tr><td>✨ <b>And more</b></td><td>Shorter tooltips, message boxes and menus in the interface colours, Ambience at 25 % when switched on, a simpler pedal menu (Host Sustain 2 removed: its sessions open in Host Sustain).</td></tr>
</table>

## 9.0.4

🐞 **Important fix:** no more stray notes when changing chords with the pedal (old notes could come back as pure, slightly out-of-tune tones).

## 9.0.2

<table>
<tr><td>✨ <b>New name</b></td><td>SympResHost is now <b>PianoToLife</b>. Same plug-in: your sessions and presets open as before.</td></tr>
<tr><td>🎹 <b>Upright key noise</b></td><td>GRAND or UPRIGHT action under KEY NOISE.</td></tr>
<tr><td>🦶 <b>Half pedal</b></td><td>A held half pedal decays naturally in one slope; the resonance follows the dampers through the whole zone; slow pedal-ups are seamless.</td></tr>
<tr><td>🎼 <b>Pedal on held notes</b></td><td>Press the pedal after the attack while still holding the keys (syncopated pedalling): the resonance now blooms in about a second, a little less the later the pedal comes, richer on chords. New <b>Held</b> control next to Pedal Catch to make it bolder or subtler.</td></tr>
<tr><td>🎯 <b>Re-pedalling and catch</b></td><td>Quick re-pedals keep their energy like a real piano; the catch is crisper in the treble, fuller in the bass.</td></tr>
<tr><td>🎚 <b>Better defaults</b></td><td>Resonance Level 0 dB is 3 dB richer (old sessions sound the same); Harmonic Balance (formerly Mode Weights) centred on a natural balance of octaves and harmonics; Pedal Damper Curve 32; Inharmonicity 50 ct; Half Pedal Damping 25–95; quieter Key / Pedal Noise at 0 dB (old sessions sound the same).</td></tr>
<tr><td>🖥 <b>Standalone</b></td><td>First launch opens at your audio card's own sample rate with a 256-sample buffer.</td></tr>
<tr><td>🎨 <b>Themes</b></td><td>NOIR &amp; OR, GRAPHITE, NOIR &amp; ROUGE or CLASSIC, chosen in the title bar.</td></tr>
</table>

All the details in the <a href="../../releases/latest">release notes</a>.

## 8.2.12

- **Musical half pedal**, **realistic pedal catch**, **Damper Noise** (felts on the vibrating strings) and a
  **MIDI player / recorder** with 16-bit bounce in the standalone app.

## 8.2.11

- **About 2× faster** resonance engine, same sound.
- **Wooden key action** and **wooden pedal** (Key Noise, Pedal Noise with VOL / MECH).
- **Output Ceiling** (true-peak limiter), TRUE PEAK and LUFS meters.

## Earlier versions

Multicore Processing (8.2.8), re-pedaling with the note's own string, Damper Slope and Release Decay (8.2.6), Ambience, Velocity Curve and the Windows installer (8.2.4), Key Noise and Pedal Noise
(8.2.1), N1X release velocity and Compact view (8.2.0), the pedal modes (8.0.98) and everything before: see the notes of each version in
[Releases](../../releases).

