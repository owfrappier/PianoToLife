<h1 align="center">PianoToLife</h1>
<p align="center"><i>formerly SympResHost</i></p>
<p align="center"><b>The piano software that brings every piano to life.</b></p>
<p align="center">🎆 🥂 <b>Happy New Year 2027 to every pianist!</b> 🥂 🎆</p>
<p align="center">
  🎹 <b>For your virtual piano (AU / VST3)</b> — it adds what is missing: live sympathetic resonance, real pedal behaviour,<br>
  the piano's noises, and it reads the release velocity and the aftertouch of keyboards such as Yamaha's hybrid pianos<br>
  (most virtual pianos ignore them). Your piano, as you know it, but alive.<br><br>
  🎚️ <b>A complete sampler made for the piano</b> — load any sampled piano or your own recordings: fast mapping tools<br>
  made only for pianos (layers, attacks, hammer colour and strike, several microphones), everything general-purpose samplers lack.<br><br>
  🎤 <b>A media player for the stage</b> — play any recording without its piano and without its voice (<b>the backing vocals<br>
  can stay</b>), with the lyrics in karaoke: made for piano bars, concerts, live shows and productions.<br><br>
  🎼 <b>Scores that follow the pianist</b> — your score, <b>a PDF</b> or a MusicXML (.mxl), scrolls with your playing: the bar you are in is found<br>
  from the notes you play and the page moves on by itself, in any key. Write your fingerings on it as fast as you type. <b>Any other PDF, even a scan</b>, opens<br>
  page by page, turned with a Bluetooth page turner or a MIDI pedal, and a whole concert follows in one list. Recordings and MIDI takes are shown as<br>
  engraved scores too, made exact with the score of the piece, and exported as a video of the score playing.<br><br>
  💡 <b>Lights in time with the music</b> — the piece playing drives your lights program (SoundSwitch…) by MIDI:<br>
  its tempo, its bars and even its chord changes, divided by 2 or 4 from a pad.<br><br>
  <b>Everything a pianist needs to play, practise and perform, in one program.</b>
</p>

<p align="center">
  <img src="screenshots/Screenshot-A.png?v=1198a" alt="PianoToLife 11.9.8: the main window (SAMPLER mode, a sampled Steinway B; the line of the MIDI player; the SCORE button right of MIX)" width="900">
</p>

<p align="center">
  <a href="screenshots/pianotolife-score-video-nocturne.mp4">
    <img src="screenshots/pianotolife-score-video.gif?v=1190" alt="SCORE VIDEO: the score appearing as it is played, over the falling notes and the keyboard" width="640">
  </a><br>
  <b>SCORE VIDEO</b> (new in 11.9.0) — give PianoToLife the score of the piece (MusicXML, .mxl): it sets it on the pianist's own playing,<br>
  note by note, and shows a finely engraved score appearing as it is played. Many presentations, from the most classic to the most artistic.<br>
  <a href="screenshots/pianotolife-score-video-nocturne.mp4">▶ The video with its sound (56 s)</a>
</p>

<p align="center">
  <a href="../../releases/latest"><b>⬇ Download the latest release</b></a> ·
  macOS 14+ (Apple Silicon) · Windows 10/11 x64 · AU · VST3 · Standalone
</p>
<p align="center">
  📖 <a href="USER_MANUAL.md"><b>User Manual</b></a> · <a href="MANUEL.md">Manuel (FR)</a> ·
  <a href="SAMPLER_MANUAL.md"><b>Sampler Manual</b></a> · <a href="MANUEL_SAMPLER.md">Manuel du sampler (FR)</a>
</p>
<p align="center">
  PianoToLife is free. <a href="https://www.paypal.com/paypalme/owfrappier"><b>♥ Donate with PayPal</b></a> or <a href="https://buymeacoffee.com/olivierfra7"><b>☕ Buy me a coffee</b></a> to support its development.<br>
  The <b>MEDIA</b> option — the MEDIA player (recordings and videos, lyrics, chords, NO VOICE / NO PIANO, MAGIC VIEW), <b>VIEW</b> (the MIDI player's view) and <b>SCORE</b> (your scores, PDF or .mxl, that follow you) — is 19 EUR or 19 USD minimum, one payment, no subscription, by PayPal or <a href="https://buymeacoffee.com/olivierfra7">Buy Me a Coffee</a> (then e-mail a copy of the payment to pianotolife@outlook.com).<br>
  ✉️ Password after your donation, no PayPal in your country, any question: <a href="mailto:pianotolife@outlook.com"><b>pianotolife@outlook.com</b></a>
</p>

<p align="center">
  <a href="https://www.youtube.com/watch?v=PwUajB3f9ZY">
    <img src="https://img.youtube.com/vi/PwUajB3f9ZY/maxresdefault.jpg" alt="Video: Chopin Nocturne Op. 48 No. 1 through PianoToLife" width="640">
  </a><br>
  <b>▶ Video: Chopin, Nocturne Op. 48 No. 1, played through PianoToLife</b> — with MAGIC VIEW and its staff
</p>

> **Who is PianoToLife for?** It is made for **sampled pianos** — the libraries you already own, or your own piano,
> which you can sample with up to 5 microphones. Its auto-mapping places the velocities, the attacks, the tonal colours
> and the dynamics as on a real piano: a fast and powerful sample editor, built on a sampling / modelling approach.
> Purely modelled pianos already compute their own resonance and pedal behaviour, so PianoToLife
> has little to add to them: it is not intended for hosting them.

## Only pedal-up samples: the rest is modelled

In **SAMPLER** mode, **all you need is the pedal-up notes** of a piano: drop them in, and PianoToLife maps them by
listening to them. It finds each sample's key, places the velocity layers and aligns the attacks of every layer and
microphone. **Everything else is modelled live**:

- sympathetic resonance;
- sustain pedal (half pedal included) and pedal noise;
- una corda;
- release and dampers.

That is the advantage of this **hybrid sampling + modelling** approach: the realism of real recordings for the strike
and its tone, and a live, physical behaviour for everything that happens around it, without hundreds of pedal-down,
release or resonance samples. A 3- to 6-layer pedal-up library is enough: PianoToLife smooths the steps between layers
so it plays like a deeply sampled piano, even when the library is badly cut or normalised.

<p align="center">
  <img src="screenshots/Screenshot-E.png?v=1150" alt="SAMPLER EDIT (11.4.4): the DRY / DENOISE / BODY panel with PHASE FIX (PIANO PLAYS ORIG. / V1-V3), MERGE MICS, PLAYS above the key panel, and the tools in their order: FILL GAPS > ALIGN ATTACKS > AUTO DYN > FIX STEPS > KEY ATTACK > KEY COLOR > AUTO COLOR > AUTO GAIN > AUTO PAN > AUTO RELEASE > SAME LAYERS" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-J.png?v=1150" alt="SAMPLER EDIT: LISTEN from one velocity to another - ALL 1-127, THIS LAYER, ITS BOUNDARY" width="520">
</p>


## The MEDIA player: play along with any recording

Load a song, a playlist, a folder or a video, and play your piano with it. The MEDIA player is an option of PianoToLife
(19 EUR or 19 USD minimum, one payment, no subscription), with VIEW (the MIDI player's view) and SCORE (the score reader).

<p align="center">
  <img src="screenshots/Screenshot-B.png?v=1150" alt="The MEDIA player with FOLDERS (DUPLICATES, STEMS READY) and the pieces (SEARCH, BY TAGS) at its left; VIDEO and KARAOKE, AUTO, SPEED, LEVEL and CEIL., Play at A4 and TRANSP., NO VOICE / NO PIANO / VOICE / PIANO, HE / SHE / BOTH, CLEAN PIANO, KEEP STEMS, STEMS READY, LIVE STEMS, LYRICS, EDIT LYRICS" width="900">
</p>

- **NO VOICE / NO PIANO / CLEAN PIANO**: the piece separated once on your computer (kept in the stems folder: Samples/Stems, or a folder you choose, shared on the network), then played
  without its voice, or without its piano so that you play the piano part.
- **LIVE STEMS** (11.3.3): a click separates the piece slice by slice; a countdown, then the piece starts again from its
  beginning without its voice or its piano while the rest is separated. **Another computer can separate for the one you
  play on**: on both, right-click FAST / QUALITY > *Choose the stems folder...* and choose the same folder shared on the
  network. Then **MASTER** on the one you play on and **FOLLOW** on the other (11.3.4): it separates what you ask.

<p align="center">
  <img src="screenshots/Screenshot-I.png?v=1150" alt="Right-click FAST / QUALITY: the stems folder (one shared on the network lets another computer separate for this one), LOCAL / MASTER / FOLLOW" width="520">
</p>

- **In tune and in your key**: *Play at A4* plays the recording at the A4 of your piano (432 to 448 Hz), and **TRANSP.**
  moves it up to 6 semitones higher or lower, its tempo kept. Both are remembered for each piece.
- **LEVEL and CEIL.**: every file at the same loudness (-12 to -23 LUFS), its own true-peak ceiling (-1 to -7 dB).
- **REC and PLAY with the MIDI**: your take and the recording start together; BOUNCE can put the recording in the file.
- **FOLDERS** and **SEARCH**: your folders of pieces as playlists, **virtual folders** (PLAYED, STEMS READY and your own
  lists), and a search that ignores case, accents and punctuation; the pieces already separated show a green dot.
- **PADS**: your pieces, videos and jingles on 80 pads, launched with a click or your MIDI controller — in the player
  (MEDIA) or over everything (PAD).
- **Any format, any audio track** (optional): with FFmpeg installed on your computer, PianoToLife also reads MKV, WebM,
  Opus, APE, WavPack, DSD… shows the picture of any video (AV1, MKV, WebM...) and lets you choose the audio track of a
  film in several languages. Install FFmpeg once: Mac `brew install ffmpeg`, Windows `winget install Gyan.FFmpeg` (in a
  Terminal), then restart PianoToLife - it is found by itself.

<p align="center">
  <img src="screenshots/Screenshot-F.png?v=1150" alt="PADS: 4 x 4 pads on 5 pages, a MIDI controller, MEDIA or PAD, TOGGLE or HOLD, MIDI LEARN" width="640">
</p>

> **Disk space.** A file that macOS or Windows cannot read directly — a video's sound (MP4, MOV...), a format decoded by
> FFmpeg (MKV, WebM, Opus...) or another audio track of a film — is decoded **once and kept** in a cache on your
> computer, so that it plays, jumps and is analysed at once afterwards: on a Mac in `~/Library/Application Support/
> PianoToLife/Video sound`, on Windows in `%APPDATA%\PianoToLife\Video sound`. The 30 newest are kept; a long film can
> take more than a gigabyte, so delete that folder whenever you like (it is made again when needed). Ordinary files
> (MP3, FLAC, WAV, AIFF, M4A...) are read directly and never copied. The separated pieces (NO VOICE / NO PIANO,
> 150–200 MB each) and the Whisper model (1.6 GB) go to your samples folder, in **Stems** and **Whisper**: choose a
> large disk for it.

<p align="center">
  <img src="screenshots/Screenshot-D.png?v=1150" alt="VIDEO with FOR LIVE: the line sung framed, the next one in full colour (the picture blurred here)" width="900">
</p>

- **CHORDS**: the chords and the key of the piece, scrolling in time with it (and transposed with it).
- **MAGIC VIEW**: the notes of the separated piano (or voice, or other instruments) falling onto a keyboard, with a
  staff.
- **VIDEO** (SCREEN before 11.3.6): a window for a second screen — the lyrics in time with the piece, over its video if it has one.

### LYRICS: found, corrected, in time

<p align="center">
  <img src="screenshots/Screenshot-C.png?v=1150" alt="LYRICS EDIT: the lyrics proposed by LRCLIB, what Whisper heard, the lines aligned on the voice; the duet menu (HE, SHE, 1, 2, BOTH, CHOIR); FIND / REPLACE, STOP, UNDO / REDO, DELETE LYRICS, TIMES" width="900">
</p>

- **LYRICS** listens to the separated voice of the piece and writes its lyrics in time (Whisper, on your computer). The
  result is a standard `.lrc` file beside the audio file, so other programs can read it too.
- **EDIT** looks for the real lyrics on LRCLIB (a free lyrics database), proposes the best ones (or others to choose),
  and aligns them on the voice heard: green words are found in the voice. Change the text, set a line's time with
  **TAP** while it plays, move them all with **OFFSET**, then **SAVE**.
- The lyrics are for your personal use only: PianoToLife never distributes lyrics.

---

## 🎆 What's new in 11.9.8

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

### Also in 11.9.7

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

### Also in 11.9.6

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

### Also in 11.9.5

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

### Also in 11.9.4

**11.9.4: open your sheet music as a PDF, write your fingerings on it, play it - PianoToLife reads the PDF scores made with a notation program, lets you annotate them, and keeps your favorites at hand.**

<p align="center">
  <img src="screenshots/Screenshot-AR.png?v=1194" alt="SCORE with EDIT open: a PDF score read by PianoToLife, the fingers typed one after the other over the notes, the next note circled; FINGERS, TEXT, COLOUR, GLASSES; the star of the favorites" width="900">
</p>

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

### Also in 11.9.3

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

### Also in 11.9.2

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

### Also in 11.9.1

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

### Also in 11.9.0

**11.9.0: scores everywhere - a score that follows you while you play, engraved scores in the MIDI view and in MAGIC VIEW made exact with the MusicXML of the piece, a video of the score playing, TEMPO and TRANSPOSE for the MIDI player; stems that work on compressed sources.**

<p align="center">
  <img src="screenshots/Screenshot-AP.png?v=1190" alt=".MXL: the score in lines in its own window, the bar being played highlighted (4 bars a line, 3 lines, transpose)" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AQ.png?v=1190" alt="The MIDI view: SCORE with the score of the piece set on the playing (IMPROVE WITH .MXL, 96 % of the notes found), TEMPO and TRANSPOSE, SCORE VIDEO" width="900">
</p>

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

### Also in 11.8.2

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

### Also in 11.8.0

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

<p align="center">
  <img src="screenshots/Screenshot-AM.png?v=1180" alt="MAGIC VIEW ALL (11.8.0): VOICE, PIANO (by hand), OTHER and BASS in note values, the chords above, a diminished chord found by the piano in orange" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AN.png?v=1180" alt="MAGIC VIEW (11.8.0): the piano's notes falling onto the keyboard, the two hands in their colours, the chords on the left" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AO.png?v=1180" alt="The media player (11.8.0): the date and time in the window's bar" width="700">
</p>

### Also in 11.7.6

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

<p align="center">
  <img src="screenshots/Screenshot-AJ.png?v=1176" alt="CHORDS (11.7.6): the tempo beside the key and the tuning, GRID, colour (the motifs)" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AK.png?v=1176" alt="CHORDS GRID (11.7.6): the piece bar by bar as a chord chart, the motifs in colour" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AL.png?v=1176" alt="The media player (11.7.6): MUTE / SOLO BASS, DRUMS, PIANO, VOICE, OTHER" width="600">
</p>

### Also in 11.7.5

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

<p align="center">
  <img src="screenshots/Screenshot-AH.png?v=1175" alt="CHORDS (11.7.5): b / #, TEMPO, and IN / OUT / RESET / LOOP" width="900">
</p>

<p align="center">
  <img src="screenshots/Screenshot-AI.png?v=1175" alt="MAGIC VIEW ALL (11.7.5): the score in flats (b), a LOOP section between IN and OUT" width="900">
</p>

### Also in 11.7.4

**11.7.4: presets from MIDI now load; the tags of a .mov are written.**

- **Program Change, PRESET + / - and PRESET (CC) load the preset.** PianoToLife took them for "SAMPLER EDIT is open"
  even when it was not, so no preset was ever loaded from MIDI (since 11.5.2). Fixed: a button or a pad (PRESET + / -),
  a CC's value (PRESET (CC)) and a Program Change load the preset at once. Under PROGRAM CHANGE in MIDI CONTROLS, "Last
  preset asked" tells what was loaded.
- **TAGS > WRITE INTO THE FILE on a .mov**: the tags were written but not read back, so the original was kept ("the new
  file does not have the new tags"). The tags of a .mov (QuickTime) are now read: written, checked and shown.

### Also in 11.7.3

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

### Also in 11.7.2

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

### Also in 11.7.0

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

### Also in 11.6.0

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

### Also in 11.5.2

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

### Also in 11.5.0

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
### Also in 11.4.8

**11.4.8: the sampler engine and every audio process with the best sample-rate conversion, in 32-bit floating point.**

- **BOUNCE at the rate you choose**: the BOUNCE options get a **Samplerate** - *44.1 kHz (CD)*, the default, or *as played*
  (the rate PianoToLife plays at, 48 kHz for instance: nothing converted, for a video). From 48 kHz to 44.1 kHz the
  conversion is clean: on the Mac, **Core Audio**'s own converter at its highest quality (Mastering, the one good Mac audio
  software relies on); on Windows, **PianoToLife's own windowed-sinc converter** (flat to 20 kHz, aliasing below -120 dB)
  - nothing to install. Measured on a PC: a bounce at 48 kHz and the same at 44.1 kHz stay within 0.2 dB up to 20.5 kHz,
  with the same length.

<p align="center">
  <img src="screenshots/Screenshot-X.png?v=1150" alt="BOUNCE options (11.4.8): Format, Resolution, Samplerate - as played (48 kHz, no conversion) or 44.1 kHz (CD) - Speed, Normalise, LUFS ceiling" width="340">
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

### Also in 11.4.7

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

<p align="center">
  <img src="screenshots/Screenshot-U.png?v=1150" alt="The media player with LIGHTS beside CHORDS" width="900">
</p>
<p align="center">
  <img src="screenshots/Screenshot-V.png?v=1150" alt="LIGHTS (right-click): ON, OUT: PianoToLife Lights, SEND: BOTH, DIVIDE: /2, MIDI PAD / CONTROLLER" width="560">
  <img src="screenshots/Screenshot-W.png?v=1150" alt="LIGHTS > MIDI PAD / CONTROLLER: a pad for each action" width="560">
</p>

### Also in 11.4.4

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

<p align="center">
  <img src="screenshots/Screenshot-T.png?v=1150" alt="MERGE MICS: the window beside the MIX - each microphone's state, the MIX's shares, the layers that differ (SAME LAYERS...), Into a free microphone or a version V1-V3" width="640">
</p>

### Also in 11.4.3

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

<p align="center">
  <img src="screenshots/Screenshot-Q.png?v=1150" alt="SAMPLER EDIT: SAME LAYERS, the reference microphone chosen" width="760">
</p>
<p align="center">
  <img src="screenshots/Screenshot-R.png?v=1150" alt="SAMPLER EDIT: KEY COLOR, already measured - TURN IT ON / MEASURE AGAIN / TAKE IT OFF" width="640">
</p>
<p align="center">
  <img src="screenshots/Screenshot-S.png?v=1150" alt="SAMPLER EDIT: KEY ATTACK, already measured (reference key, strength) - TURN IT ON / MEASURE AGAIN / TAKE IT OFF" width="640">
</p>

### Also in 11.4.2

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

### Also in 11.4.1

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
  Once done, ALIGN ATTACKS is lit (11.4.2; it read ORIG. ATTACKS in 11.4.1): a click puts the samples' own attacks back at any time, even after SAVE. A line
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

<p align="center">
  <img src="screenshots/Screenshot-L.png?v=1150" alt="MAGIC VIEW (MIDI): PLAY / PAUSE, STOP, BAR 117 : 4, 4/4 117 BPM, GO TO BAR, the time; a line and a number at each bar, the beats fainter; STAFF above" width="900">
</p>

### Also in 11.4.0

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

<p align="center">
  <img src="screenshots/Screenshot-K.png?v=1150" alt="AUTO COLOR: SOFT, MEDIUM, HARD, Never brighter than the reference (on), Never darker than the piano is (off)" width="520">
</p>

### Also in 11.3.8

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

### Also in 11.3.7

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

### Also in 11.3.6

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

### Also in 11.3.5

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

### Also in 11.3.4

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

### Also in 11.3.3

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

### Also in 11.3.2

**Windows: the session is always kept when PianoToLife closes.**

- The session (the instrument, its version ORIG. / DRY, the Piano Model, the last preset) is written as soon as the
  window closes, before anything else. On Windows, with folders on network drives, PianoToLife could stay running after
  its window was closed and the session was not written: it then reopened an older state (another version, another
  Piano Model, a preset renamed since not reopened).
- On Windows, the closing can no longer stay blocked: PianoToLife always ends a few seconds after its window is closed.

### Also in 11.3.1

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

### Also in 11.3.0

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

<p align="center">
  <img src="screenshots/Screenshot-G.png?v=1150" alt="TEMPERAMENT (SAMPLER): Equal, Stretch 100 %, FIX KEYS and CLEAR FIX, the table Recorded / Played / Shift" width="640">
</p>

<p align="center">
  <img src="screenshots/Screenshot-H.png?v=1150" alt="TEMPERAMENT (HOST): the hosted piano tuned to Equal, Stretch 100 %, FIX KEYS, EXPORT .txt + .scl" width="640">
</p>

### Also in 11.2.6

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
- **Measured speeds**, and which computer for the stems: see [Requirements](#requirements).

### Also in 11.2.5

**PADS for the live, and your separated pieces at a glance.**

- **PADS** (left of FOLDERS): 4 x 4 pads on 5 pages that slide. Drop audio or video files on them — each pad shows the
  cover or a picture of the video — and play them with a click or your **MIDI controller (MIDI LEARN** per pad and for
  the pages; it works with the window closed). **MEDIA** pads play in the media player (stems, lyrics, SCREEN...);
  **PAD** pads play over everything and add up (their own level). **TOGGLE** (a click plays, another one stops) or
  **HOLD** (plays while held).
- **No pop, no click**: 100 ms fades when a pad starts or stops, and each piece of the player comes in smoothly.
- **STEMS READY**: a virtual folder that fills itself with the pieces already separated — and everywhere, a **green dot
  and bold names** show the pieces whose NO VOICE / NO PIANO is instant.

### Also in 11.2.4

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

### Also in 11.2.3

**Virtual folders, the media at the LUFS you choose, and the DRY version kept.**

- **VIRTUAL FOLDERS** (in FOLDERS): **PLAYED**, the 500 pieces played last, newest first (remove what you don't want),
  and **your own lists**, named as you like, filled from your folders (with a search) or from anywhere on the disk.
  Only links: nothing is copied. Each list is an `.m3u` file (VLC, Music... read it too).
- **The media at the LUFS you choose**: the player's VOL starts at **0 dB** (it was -6 dB, under the LEVEL chosen), goes
  back to 0 dB when LEVEL or CEIL. changes, and a double-click puts it at 0 dB. First opening: LEVEL **-20 LUFS**,
  CEIL. **-7 dB**.
- **SAMPLER: the version kept** (ORIG. / DRY n): each instrument comes back with the version it played last — when you
  choose it again in the list, and when you come back from HOST mode (it came back as ORIG.).

### Also in 11.2.2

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

**And in 11.2.2**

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

### Also in 11.1.7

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

### Also in 11.1.6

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


### More screenshots (11.4.1)

<p align="center">
  <img src="screenshots/Screenshot-N.png?v=1150" alt="MAGIC VIEW (Media) with STAFF, CHORDS with HE / SHE / BOTH, and the MEDIA player" width="900">
</p>
<p align="center">
  <img src="screenshots/Screenshot-M.png?v=1150" alt="The compact view: the MIDI player's line with BAR n : b" width="700">
</p>
<p align="center">
  <img src="screenshots/Screenshot-O.png?v=1150" alt="LOAD MIDI's menu: a folder, a playlist, LOOP, the MIDI files' controllers / tuning / channels, the recent files" width="640">
</p>
<p align="center">
  <img src="screenshots/Screenshot-P.png?v=1150" alt="REC by a MIDI controller (LEARN), and REC and PLAY with the media's audio (SYNC)" width="640">
</p>

The full history of the earlier versions: **[CHANGELOG.md](CHANGELOG.md)**.

## What it does

Most virtual pianos sound beautiful note by note, yet something is missing as soon as you
really *play*: the halo of strings ringing in sympathy, the bloom of the sustain pedal, the
way a chord changes colour as the dampers lift, the subtle breath of half-pedalling.
Built-in "sympathetic resonance" and "sustain resonance" options are often static,
generic, or simply absent.

**PianoToLife** hosts your favourite piano plug-in and adds a physically modelled
**sympathetic resonance and sustain engine** around it.

### Driven by the real sound of your piano

PianoToLife does not add a generic reverb or a canned resonance sample. The free strings
are set into vibration by **the actual audio of the piano you play**: every note, every
velocity, every nuance of the samples feeds the resonating strings in real time, exactly
as the soundboard of a real piano carries the vibration of one string to the others.

### Calibrated for each piano

Each piano can be **calibrated precisely** with the built-in **automatic capture**.
PianoToLife plays the **88 notes pedal up**, one by one, and analyses the real partials,
their tuning, their inharmonicity and their decay times. It then builds a resonance model
unique to that instrument (done once; rendered offline in the standalone since 10.7.0). Since 9.5.0 it also records
short strikes at up to 8 velocities (since 9.5.2 in the middle of the piano's real layers, found first on A4), which adapt the una corda to your piano, warns you if anything
clipped and cleans the model automatically. A model of a sampled concert
grand (V8) is included and ready to use.

Since 9.4.2 the resonance follows the exact partials of the model, string by string: **capture
a model for each piano you use**. With the model of another piano, many strings no longer
match and the resonance is clearly poorer.

Before capturing, set the hosted piano **as loud as possible without clipping**, with **no reverb,
compression or other effect**, and with **everything switched off that is not the plain note**
(release samples, sustain / pedal resonance, sympathetic resonance, key and pedal noises),
and with the piano's own **velocity curve set to linear** (no smear or progressive velocity).
Preferably the close microphones: room microphones put the hall into the model. If you play with hall microphones,
use PianoToLife's REVERB (ALGO or IR) to put the hall back.

**Models captured before 9.4.0:** they still work, but the capture is much richer since 9.4.0
(up to 255 partials per note instead of 48, the high harmonics of the bass strings that make
the "harp" of the sustain). Capture your piano again to get the new sound.

### Features

- **Every string can resonate.** The resonance comes from a model of the real partials of
  each string, measured from the piano you host. A held key frees its string; the pedal
  frees them all — exactly like the dampers of a real grand.
- **Real half-pedalling.** Resonance and damping follow the pedal continuously, from the
  first touch of the dampers to full sustain. In Host Sustain, held notes carry on as their
  own string with a fast-dying part and a long residue, like a real grand. Pedal-up / pedal-down transitions, chords
  caught in the pedal, syncopated pedalling and sostenuto behave naturally.
- **Pedal catch.** Press the pedal just *after* the notes and the strings still sounding
  feed the freed strings — gently, as on a real instrument. In Host Sustain, during a pedal
  change, a key released just before the pedal comes back down keeps its piano note; a note
  caught just after its release comes back through its own string, at a level that depends on how
  quickly you catch it; quick re-pedals fade naturally from one to the next. Keys still held when the
  pedal goes down (syncopated pedalling) bloom in about a second, with their own **Held** control.
- **Your piano's dampers.** **Undamped Keys Above** sets the last key with a damper, as on
  your piano: the strings above it ring freely and are never damped. The pedal frees every
  damped string below it (**Sustain Free To**), and with a **Bösendorfer Imperial** the left
  handle of Sustain Free To goes down to C0 to free its extra bass strings too.
- **Bass and treble dampers.** Damper Damping and Slope set how fast the dampers stop the
  strings, longer in the bass, shorter in the treble.
- **Natural string release.** When a damper falls, the partials of the string die away
  progressively instead of being cut. This includes the high harmonics, the duplex scale,
  the undamped treble strings and the slow beating of the bass unisons. It can replace
  weak or missing release samples, or blend with the ones your piano already has.
- **Honest colour.** Measured inharmonicity, per-string decay times, and the colour of strings
  driven through the bridge (not by the hammer), with up to 255 measured partials per note.
- **Selective coupling.** A free string answers only the partials that really match it, so
  neighbouring strings beat gently against each other as on a real piano. **Fullness** and
  **Shimmer** set how much the free strings answer on their low and upper partials.
- **Clear, accessible interface.** The detailed resonance settings fold away in a drawer and
  read **Default** at their default value, and the **DEFAULT** button in the drawer bar resets them all; the whole interface works with screen readers (Narrator / NVDA,
  VoiceOver) and from the keyboard.
- **Damper mechanics view.** A live, realistic view of the dampers and strings, at no
  CPU cost; the strings of the keys still held are shown in orange.
- **Efficient.** A highly optimised engine (about 2× faster since 8.2.11), plus an optional
  multicore mode that shares the resonance between CPU cores.
- **Compact view.** Fold the interface into a small bar while you play.
- **Una corda.** With **Una Corda: Simu**, the soft pedal works with any piano: a softer,
  rounder note adapted to each piano, and the unstruck string ringing in sympathy. With
  **Una Corda: BP**, your piano's own una corda samples play as before. Click the SOFT pedal to set its
  LEVEL and TONE to your taste (10.8.0).
- **Recorded Room AUTO CAL.** Measures the room recorded in your samples and puts everything PianoToLife adds in the
  same room, at the same level (10.8.0; called Ambience before 10.9.3). Not a reverb: REVERB (ALGO or IR) is the hall.
- **Layer detector and velocity calibration.** Find your piano's real velocity layers on A4
  in about 1 min 20 s, then calibrate its dynamics on a real concert grand, grand or upright;
  export the result as text. A large velocity curve, with your keyboard's real range (LEARN) stretched onto it
  (10.8.0).
- **Key and pedal noises.** A wooden key action (hammer back on its rest, key landing,
  repetition in the escapement), and a sustain pedal with its wooden thumps, the felts on the
  strings and the freed (mostly bass) strings ringing — following the pedal's travel and speed,
  each with its own volume.
- **Felt-Contact.** The felt touching a string that still vibrates when a key or the pedal lets
  the damper fall, made from each note's real partials and following your release speed, with
  its own volume and colour.
- **Listen to each part.** Full Piano = Piano Only + Half/rel/catch Pedal + Symp Res + Release + Noises + Room:
  hear any combination of parts, kept in the preset.
- **MIDI player (standalone).** Load, play, record and save MIDI, and bounce — offline, as fast as your computer can —
  to WAV, AIFF, FLAC or CAF, 16 or 24 bits / 44.1 kHz, to compare settings on exactly the same performance.
- **Take the room out of the samples (SAMPLER, 10.9.0).** DRY / DENOISE keeps the partials and their beats, protects
  the strike and takes out the room and the hiss, into a separate 24-bit FLAC container; then choose the room with the
  REVERB. The original samples are never touched.
- **Coherent fundamentals (10.9.3).** AUTO BODY measures the share of the fundamental of every sample and makes it
  coherent, layer by layer and key by key, with the piano's own proportion; GLOBAL gives back what close microphones lose.
- **Your own reverb (10.9.2).** Beside the Piano Hall, a zero-latency convolution reverb with the impulse responses
  you choose (WAV / AIFF / FLAC, mono, stereo, true stereo), level matched, DECAY and DAMP still at hand.
- **32-bit floating-point engine.** Everything — the hosted piano, the sampler, the resonance, the Recorded Room, the effects
  and the Ceiling — is processed in 32-bit float, so even the softest notes keep their full quality. BOUNCE renders in
  32-bit float, then writes 16 or 24 bits.
- **Output Ceiling and meters.** A transparent true-peak safety limiter, TRUE PEAK MAX and
  LUFS short-term / long-term, and an output level meter; OUTPUT stereo / swap / mono (10.8.1).

## Why sustain is not a separate effect

Many virtual pianos offer "sustain resonance" and "sympathetic resonance" as two separate
effects. On a real grand piano they are **one and the same phenomenon**. The sustain
pedal does nothing more than lift every damper at once:

| What you do | What happens inside the piano |
|---|---|
| One key held | One string is free to vibrate |
| A chord held | A few strings are free |
| Pedal down | **Every** string is free |
| Half pedal | Every string is free, but still lightly touched by the dampers |

One physical mechanism, simply more or fewer free strings, more or less damping.
PianoToLife models exactly that, with a single engine. That is why pedal-up / pedal-down
transitions, half-pedalling, chords caught in the pedal and a single held note all sound
natural. There is no switching or cross-fading between two effects, only the same strings
being freed or damped.

### The release, too

When a key is released or the pedal comes up, the dampers do not cut the sound like a
switch. The felt lands on the vibrating string and damps it progressively, some partials
dying faster than others depending on where the damper touches the string.
PianoToLife **re-creates this release**. The string's own partials, taken from the real
sound of your piano, die away gently as the damper settles, with a lighter or firmer touch
depending on how you release the key or the pedal. With half-pedalling, the dampers resting
lightly on the strings keep damping them softly instead of stopping them.

### Your piano's release, PianoToLife's release, or both

The release is part of the resonance: when a damper lands, the string and its harmonics die
away with the rest of the instrument. Release samples vary a lot from one virtual piano to
another (rich, weak or missing), so PianoToLife lets you choose with **Release Level**, right
under Resonance Level:

- **PianoToLife's release (recommended)**: turn the release off in your piano (e.g. release
  at −inf) and keep **Release Level** on. The release comes from the real partials of
  each string and follows the resonance, the dampers and the **Recorded Room**.
- **Your piano's own release**: untick **Release Level**, and keep the release of your piano.
- **A blend of both**: keep your piano's release a little lower and adjust **Release Level**
  around **Default**: PianoToLife adds what the samples lack (brighter high harmonics, the
  shimmer of the duplex scale, a longer, beating decay in the bass).

What the re-simulated release contains:

- **Up to 24 partials** of the string, taken from the real sound of your piano, continue
  and die away as the damper settles (**Fast** makes the damper contact more immediate).
- **Ring**: part of the energy passes through the bridge into the **undamped treble
  strings** and the **duplex scale**, which keep shimmering briefly, as on a real grand.
- **The duplex scale is already in your pedal-up samples**: the aliquot sections ring with
  every note, so they are part of each piano's recorded signature. The sympathetic resonance
  is built from those same samples (the Piano Model capture), so it carries your own piano's
  duplex colour too, not a generic one added on top. The **Ring** setting brings the duplex
  shimmer of the undamped keys out more or less.
- **In the bass**, the release lasts longer and the strings of a unison **beat** slightly,
  because they are never damped at exactly the same instant.
- **Release Weights** balances the colour of the release: 100 % keeps the partials as
  recorded; lower values bring up the high harmonics without changing the overall level
  (default 100 % since 9.4.0). It works like **Harmonic Balance** does for the resonance.
- **Release Decay** (in the drawer) sets the length of the release tail; it also follows
  Damper Damping and Slope, so it is longer in the bass.
- The release belongs to the resonance engine: switching **SYMPATHETIC RESONANCE** off
  switches it off too.

### Your release gesture counts

How fast you let a key come up changes how the damper lands, so PianoToLife listens to it:

- **Note-off (release) velocity** from keyboards that send it (Keyboard: **Release Velocity
  1-127**): a slow release gives a softer, longer damping; a quick one stops the string more
  firmly. An adjustable curve lets you match your keyboard.
- The **Keyboard** menu adapts PianoToLife to your keyboard:
  - **Standard** (default): works with every keyboard. Keyboards without release velocity
    send 0, 64 or 127 on every key release; PianoToLife reads every release as the calibrated
    normal release (the Note-Off Floor and Curve have no effect in this mode). Use **Release Decay** to
    make the release shorter or longer.
  - **Release Velocity 1-127**: for keyboards that measure how fast you release the keys
    (many Roland, Kawai, Kurzweil...) or behave in their own way. Their 1-127 range drives
    PianoToLife's dampers, release and key noise, fine-tuned with the **Keyboard Note-Off Curve**
    (above 32 = firmer releases). The **Keyboard Note-Off Floor** sets the value of the slowest
    release, so very low values, often sent by mistake, are read as a slow release, never an
    endless one. Check in the **MIDI Monitor**: your key releases should show
    many different values.
  - **Kawai VPC1**: made for the VPC1, whose release velocity stops around 100 and easily
    drops to 1 on a slightly slow release. Normal releases sound normal, slow ones stay
    natural. If it does not suit your playing, adjust the Keyboard Note-Off Floor and Curve or
    go back to Standard.
  - **N1X or others** (Yamaha N1X and similar Yamaha hybrids): these instruments report
    the key position through polyphonic aftertouch, only while the key comes back.
    PianoToLife measures the time the key takes to return and turns it into release
    velocity (no aftertouch at all = a very fast release). It can filter the aftertouch
    and CC19 messages so the hosted piano does not receive them.
  - **Yamaha P-525**: measures the timing of the release information the P-525 sends and
    turns it into release velocity.
  - In every mode but Standard, the release goes through the **Keyboard Note-Off Floor**
    (1 to 16, default 16) and the **Keyboard Note-Off Curve**, on PianoToLife's internal 0 to 64 scale
    (64 = a normal release; from a 1-127 keyboard, 64 and above = normal, as the MIDI rule says); PianoToLife's dampers, release and
    key noise use the result. **Note-Off to Host** chooses what the hosted piano gets: **Var**
    (the same value), **64** (always a normal release, no double treatment), **127**, or **Raw**
    (what the keyboard sent).
- **Silent Key** (list next to SYMPATHETIC RESONANCE): a silent key press lifts the damper
  without playing a note, so the string is free to resonate (play a chord over it, or hold it
  while lifting the pedal). **≤ 1** (default), **≤ 2**, **≤ 3** = notes at that velocity or lower;
  **Disklavier / N1** = polyphonic aftertouch 127 / 0, as sent by the Yamaha AvantGrand N1 and
  Disklavier XP (all velocities play in that mode); **Off** = none. The **MIDI Monitor** button
  shows, on the same line, what the keyboard sends, the release velocity PianoToLife's engine reads,
  and what is sent to the piano, with every difference highlighted.
- The speed at which you **lift your foot off the pedal** shapes the damping of all the
  strings in the same way.
  - **Progressive dampers** (always on): a light damper contact — a slow key or pedal
    release, or half-pedalling — silences the upper partials first while the fundamental
    lingers, like a real grand. A firm contact stops every partial together.
  - **Pedal Release Time** (default 80 ms): the fastest a released pedal can come back up. A
    pedal let go at once, or an on/off pedal, lands the dampers as if it took this long, so
    the sound does not stop abruptly; slower releases are measured as they are.

## Requirements

| | macOS | Windows |
|---|---|---|
| **System** | macOS 14 Sonoma or later | Windows 10 / 11, 64-bit (x64) |
| **Processor** | Apple Silicon (M2 or later recommended). Intel Macs are not supported. | Intel / AMD x64 (also runs on Windows on ARM through emulation) |
| **Formats** | Audio Unit, VST3, Standalone application | VST3, Standalone application (ASIO) |
| **Hosted piano** | Any AU or VST3 piano plug-in built for Apple Silicon | Any x64 VST3 piano plug-in, installed in `C:\Program Files\Common Files\VST3` |
| **Separation (stems)** | The Apple Silicon GPU (CoreML; Metal for the fallback engine) | A graphics card through Vulkan: an NVIDIA RTX with 8 GB of video memory or more recommended; AMD works; integrated Intel graphics are very slow |

### Separation speed (measured, December 2026)

| Computer | Stems | LYRICS (a piece of 3 min 25 s) |
|---|---|---|
| Mac mini M2 Pro (16 GB), PianoToLife 11.8.2 | a piece of 4 min 50 s in 1 min 30 s (2 min 48 s before 11.8.2) | 8–9 s |
| Windows laptop, NVIDIA GeForce RTX 5050 Laptop (8 GB), Intel i7-13650HX | a piece of 3 min 25 s in 39 s | about 6 s |

Each piece is separated only once, then kept. Since 11.8.2 a Mac separates on its graphics card: about 19 s per minute
of music on an M2 Pro, against about 11 s with a recent NVIDIA RTX card, even a laptop one (about 1.6 times faster).
On the Mac the very first separation takes 1 to 2 minutes more, once only (the engine prepared for that Mac). Without a
graphics card (the processor only), a piece can take 20 to 30 minutes. LYRICS: the first time, the Whisper model
(1.6 GB) is downloaded once, and on a PC the graphics card's driver prepares itself (a few seconds more).

**Help complete this table.** If you have a **Mac with Apple Silicon** (M1 to M6, any model) or a **PC with an NVIDIA
RTX card**, time a separation (QUALITY) and send your result to pianotolife@outlook.com: your computer (Mac model and
chip, or the RTX card and its video memory), the length of the piece and the time (not the very first separation on a
Mac). Results from other computers are not needed: without an RTX card or Apple Silicon, the separation is much slower.

On macOS, the plug-in does not load in a host running under Rosetta.

### macOS

1. Download `PianoToLife-<version>-macOS-AppleSilicon.pkg` from
   [Releases](../../releases/latest).
2. Double-click it. The installer is signed and notarized by Apple: no security warning.
3. Choose what to install: Audio Unit, VST3 and/or the standalone application.
4. In your DAW, insert **PianoToLife** as an instrument, then load your piano inside it
   with **Scan AU + VST3** / **Open AU or VST3**.

Optional integrity check:
```
shasum -a 256 PianoToLife-<version>-macOS-AppleSilicon.pkg
```
and compare with the `.sha256` file of the release.

### AU or VST3? (macOS)

Use PianoToLife in the **same format as your DAW**, and host a piano **in that same format**:

| You use | PianoToLife to insert | Pianos offered |
|---|---|---|
| Logic Pro, GarageBand, MainStage | **AU** | AU pianos |
| Cubase, Reaper, Studio One, Live… | **VST3** | VST3 pianos |
| Standalone app | — | AU and VST3 pianos |

- An older session or preset whose piano is in the other format reopens with its
  PianoToLife settings, but **without the piano**: just choose the piano again in the
  right format.
- Instruments that exist only as VST3 cannot be hosted in PianoToLife AU (and vice versa).
- In the standalone app, avoid switching from the VST3 to the AU of the same instrument:
  PianoToLife will offer to restart.

Tested on macOS in **Logic Pro and GarageBand (AU)** and **Reaper (VST3)**, with very good
performance in Reaper.

### Windows

1. Download `PianoToLife-<version>-Windows-Setup.exe` from [Releases](../../releases/latest)
   and run it: **Install for all users** (recommended: the VST3 goes to the standard folder
   every DAW scans) or **for me only** (no administrator rights: the VST3 goes to
   `%LOCALAPPDATA%\Programs\Common\VST3`; add this folder in your DAW if needed).
   Or download the `.zip` and copy the files yourself (steps 2 and 3).
2. **VST3 location:** PianoToLife only scans `C:\Program Files\Common Files\VST3`. Make sure
   your piano's VST3 is there (move it or re-run its installer if needed).
3. To use PianoToLife in a DAW, copy the **whole** `PianoToLife.vst3` folder to
   `C:\Program Files\Common Files\VST3`.
4. The `.exe` is not digitally signed yet: if Windows shows *"Windows protected your PC"*,
   click **More info → Run anyway**.
5. Standalone: **Options → Audio/MIDI Settings…**, choose **ASIO** and your audio
   interface's driver (or ASIO4ALL / FlexASIO), then **Scan VST3** and load your piano.
6. **SCORE VIDEO needs FFmpeg on Windows** (11.9.0; it is not given with PianoToLife): open PowerShell and type
   `winget install -e --id Gyan.FFmpeg`, then start PianoToLife again - it finds FFmpeg by itself. Without FFmpeg no
   video is written. FFmpeg also lets the MEDIA player read more file formats.

Tested in Ableton Live 12 (VST3).

## Setting up your piano (important)

PianoToLife provides the resonance and the sustain behaviour itself, and it listens to
the **dry** sound of your piano to drive the strings. So, **in the hosted piano**:

- **turn off** every *sympathetic resonance*, *string resonance*, *sustain resonance* or
  *pedal resonance* option;
- **turn off all reverb, effects and compression** (convolution rooms, ambience, EQ /
  "tone" effects, limiters, stereo wideners…). Otherwise the resonating strings would be
  fed with the room and the effects instead of the strings, and the calibration capture
  would measure them too;
- then follow the setup of your **pedal mode** below (sustain samples, key noise);
- set **Undamped Keys Above** to the last key with a damper on that piano (Steinway D: G6,
  Shigeru Kawai: A#6...), and with a Bösendorfer Imperial drag the left handle of
  **Sustain Free To** down to C0.

Need a room or some compression? Use **PianoToLife's own Piano Comp and Reverb**
instead: they are placed *after* the resonance engine, so the resonance stays clean and
the whole instrument goes through the same room. Any other effect can of course be
inserted after PianoToLife in your DAW.

Remember that the CPU load shown by your DAW for PianoToLife **includes the hosted piano**,
with its own settings and number of microphones.
On a slower computer, or if the CPU load is too high with the pedal down, try
**Enable Multicore Processing** first (same sound, the resonance is shared between cores), then
lower **Max Free Strings (CPU)**: fewer strings resonate at the same time, for a slightly
thinner halo.

#### About CPU meters

Each DAW measures the load differently, so the same work can look very different:

- **Activity Monitor (Mac)** shows the % of **one core** for each process (it can go above
  100 %); the **Windows Task Manager** shows by default the % of the **whole processor**. A plug-in
  computes on its track's audio thread, so its own work looks concentrated on one core while a
  multicore engine looks spread out. Compare the whole CPU, and above all listen for
  crackles.
- **Logic Pro** shows one bar **per core**, for the track played live with the small I/O
  buffer — the most demanding case. 50–60 % on one bar with the pedal down is normal and
  safe as long as there are no crackles. Helpful: a larger **I/O Buffer Size**,
  **Process Buffer Range: Large**, **Multithreading: Playback & Live Tracks**.
- **Reaper** shows by default an average over **all cores** (a few % can mean 30–40 % of
  one core), and computes tracks ahead of time. For a closer comparison, open
  **View → Performance Meter** (per-track and RT CPU).
- **Cubase** shows an average and a real-time **peak** (the peak behaves like Logic's
  bar); **ASIO-Guard** lowers the load of tracks that are not played live.
- **Ableton Live** shows the average time spent against the buffer; Live 12 can also show
  the load per track.

What matters is **no crackles and no overload message**. The heaviest case is playing
long glissandos with the pedal held down (hundreds of partials ringing at once). If you
hear crackles: raise the buffer size, try **Enable Multicore Processing**, then lower
**Max Free Strings (CPU)**.

### Pedal mode: Host Sustain, Host Sustain (stacked), Host Sustain (strict) or Pass-through?

**What are "sustain samples"?** Many sampled pianos contain two sets of recordings of
every note: one played with the pedal **up**, and one with the pedal **down**. The
pedal-down recordings include the sympathetic resonance of the whole instrument,
*frozen at the moment of the recording*. PianoToLife builds this resonance itself, live,
from the strings that are really free at each instant. If the piano also plays its
pedal-down samples, the resonance is there twice, and the frozen one does not follow
your pedalling.

The pedal section of PianoToLife shows what to turn off in the piano for the selected
mode.

**Pedal: Host Sustain (default) — recommended for most pianos.**
Some pianos give no way to turn off their sustain
effect or their pedal-down samples. Host Sustain keeps the pedal away from the piano: it
only plays its pedal-up (dry) samples, and PianoToLife holds the notes itself. Half
pedal, pedal catch, sostenuto and restriking are all included. A note struck again under the
pedal behaves like a hammer on a string that still vibrates: a **softer** strike rings over the
previous one (a loud note is never cut by a soft repeat), a strike **at least as loud** replaces
it. **Every strike gets its own Note Off** when the note is finally released,
so pianos that keep one voice per strike or count the keys never keep a note hanging.
It works with every piano tested (see **Tested pianos** below).
In the piano, turn off:
- **all Key Noise / release noise** (PianoToLife sends the Note Offs when the pedal comes
  up, so these noises would come at the wrong moment);
- its **sympathetic resonance / string resonance**, including pedal-up resonance.

With Host Sustain, half-pedalling keeps the piano's clean pedal-up sound while
PianoToLife's resonance fades progressively (treble dampers first). The result is a real
gradient, even with pianos whose own half pedal only switches between full samples.

**Pedal: Host Sustain (stacked).**
Same as Host Sustain, but every strike under the pedal rings over the previous ones, even a
louder one. For pianos that play a damper / release noise at each restrike. Set up the piano
exactly as for Host Sustain.

**Pedal: Host Sustain (strict).**
Same as Host Sustain, but every restrike under the pedal first gets the Note Off of the previous
strike, even a softer one. For scripted libraries that ignore a softer restrike of a note they still
hold. A softer restrike starts at the level the previous
strike still had (from its decay in the piano model), so the sound does not drop. Set up the piano
exactly as for Host Sustain.

Changing pedal mode (or una corda mode) lifts the pedals for everyone until you move the pedal again.

**Pedal: Pass-through.**
The piano receives your pedal and handles its own dampers, half-pedal and releases.
In the piano:
- turn off its **sustain samples** (pedal-down samples / "pedal resonance");
- turn off its **sympathetic resonance / string resonance**;
- **keep** its *half-pedal* and *repedalling* options.

Set **Half Pedal Damping Start / Full** to match your piano (defaults match our
reference concert grand).

### Tested pianos

| Piano | Pedal mode | Notes |
|---|---|---|
| **VSL Synchron Steinway D-274** | Host Sustain | Reference: default settings are tuned on it. VSL does not let you turn off its sustain samples. Turn off Key Noise, reverb and compression in VSL; use the **close mics** as much as possible. Keep **Ambience** at its **Default** with VSL's release at −inf: PianoToLife's release then carries the room the VSL release samples had. Confirmed on Mac and Windows (Intel Ultra 9 285H, 64-sample buffer). Example player presets: `PianoToLife-Example-Presets-VSL-D274.zip` in the latest release. |
| **VSL Synchron CFX** | Host Sustain | Works well ("they sound really good"). Key Noise off in VSL. |
| **VSL Synchron Concert D 1887** | Host Sustain | Works well with a captured SR model. |
| **VSL Synchron Imperial** | Host Sustain | Not tested yet — feedback welcome. Drag the left handle of Sustain Free To down to C0 to free its 9 extra bass strings. |
| **Kontakt pianos** (e.g. The Grandeur) | Host Sustain | Work well. Turn off Key Noise and the sympathetic / string resonance of the instrument. Pass-through also works if the instrument lets you turn off its sustain samples. |
| **Ivory 3** (Synthogy) | Host Sustain or Pass-through | Works in both modes. Turn off *Sympathetic Resonance* in the Ivory preset (and *Sustain* in Pass-through). To our ears the resonance and sustain even sound better than Ivory's built-in ones — a subjective opinion, not a promise. |
| **Session Keys** (Native Instruments, Kontakt) | Host Sustain (strict) | Its script ignores a softer restrike of a held note: use **Host Sustain (strict)**. Pass-through also works if you turn off its own pedal / resonance options. |
| **Galaxy Vintage D** (Kontakt) | Host Sustain | Works well; ANALYSE finds its 16 layers. Turn off its own resonance, pedal noises and reverb. |
| **Korg SGX-2** | Host Sustain (stacked) | In plain Host Sustain, a note struck again under the pedal can be cut abruptly; not in (stacked). Turn off its release, resonances, noises and effects, and make one capture for each of its pianos. |
| **UVI Modern D** | Host Sustain | Works, and a restruck key no longer stays drawn down. **Keep Modern D's own release on and switch PianoToLife's Release Level off**: Modern D's release cannot be switched off cleanly (Off also cuts the note before its natural decay). Switch off Sustain and Sympathetic Resonance in Modern D and let PianoToLife play them. |
| **AcousticSamples C7** | — | "Flawless" (user report, Windows). |

Other VSL pianos: use **Host Sustain**, with Key Noise turned off in VSL.

## Enjoying PianoToLife? Donate

PianoToLife is free, and it took months of listening, measuring and comparing with real
pianos. If it has given your piano a new life, you can say thank you — the price of a
couple of coffees, **10 € or 20 €**, keeps the project moving:

<p align="center">
  <a href="https://www.paypal.com/paypalme/owfrappier"><b>♥ Donate to PianoToLife (PayPal)</b></a> · <a href="https://buymeacoffee.com/olivierfra7"><b>☕ Buy me a coffee</b></a>
</p>

Every contribution, however small, is read, appreciated and turned into new versions.

## Naming your samples (AUTO NAME)

The key is found from the sound; the **layer** is safest from the name. AUTO NAME (on by default) uses it when every
layer of a key carries one of these, as a separate word: dynamics `Piano_C4_mp.wav` (ppp … fff), velocity range
`Piano_C4_033-064.wav`, velocity `Piano_C4_v64.wav`, layer number `Piano_C4_L3.wav`. Use one style for the whole
library; a note, a microphone (`mic2`) or a round robin (`rr2`) is never read as a layer.

## Distributing sampled pianos made with PianoToLife

Making sample sets with PianoToLife and playing them for your own use is free.
**Any public distribution of a sampled piano made for PianoToLife's sampler** (sample sets,
`.ptlset` / `.wptl` files, `[SAMP]` presets), **free or paid, requires my prior authorization.**
Please contact me at [pianotolife@outlook.com](mailto:pianotolife@outlook.com) before publishing anything: together we will set up its
protection (encrypted container, password) and the way it is distributed.

## Feedback

Found a piano that works (or doesn't)? Please open an
[issue](../../issues) with the piano name, its version, your pedal mode and your
PianoToLife settings.

## About

PianoToLife is developed by **Olivier Frappier**, pianist.
The code was designed and written with the help of **Claude** (Anthropic) and other AI
assistants, guided by many hours of listening tests and comparisons with real pianos.
Built with the JUCE framework. Scores (11.9.0): drawn with the Bravura music font (Steinberg, SIL Open Font License 1.1). PDF scores (11.9.4): opened with PDFium (BSD); their signs known by the shapes of six music fonts (11.9.6, SIL Open Font License 1.1: Score-fonts-OFL.txt). Stems on the Mac (11.8.2): run by ONNX Runtime (MIT) with CoreML. Note reading (11.8.0): the piano transcription model of Q. Kong et al. (CC BY 4.0,
with permission) and the singing transcription model of S. Yong, L. Su and J. Nam (MIT), run by ONNX Runtime (MIT).
Beats and bars (11.9.8): the model "Beat This!" of F. Foscarin, J. Schlüter and G. Widmer (JKU Linz, MIT).
Photo in the Resonance drawer: Pexels, "Inside of a piano"
(Pexels licence).

The source code is not public; this repository hosts the official releases only.

---

<sub>
© 2026 Olivier Frappier. All rights reserved.<br>
Steinway, Vienna Symphonic Library / VSL, Synchron, Ivory / Synthogy, Kontakt / Native
Instruments, Korg, Yamaha CFX and Bösendorfer Imperial are trademarks
of their respective owners.
PianoToLife (formerly SympResHost) is an independent product and is not affiliated with, endorsed by or
sponsored by any of them. "Steinway D-274" designates the sampled instrument used for the
built-in resonance model.<br>
VST is a registered trademark of Steinberg Media Technologies GmbH.
Audio Unit and macOS are trademarks of Apple Inc.
</sub>
