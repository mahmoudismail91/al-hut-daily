# Daily Mixer journal

A running conversation between Al Hut and Claude about the pieces, the mixer as an instrument,
the images, and what to publish. Newest first.

## December 2026: screen films

- 1 Dec and 12 Dec: two screen films of the mixer making a relaxing piece (for a festival and Vimeo), recorded in a
  real browser window with the drawn cursor moved by hand, mixer WAV synced under the picture, gently mastered to -16 LUFS.
- Al Hut, 12 Dec: no need to record video next time. Make the music only unless he asks for a film.

## 23 November 2026: textures vs melody, mastering

- No pieces between 23 Oct and 23 Nov: the daily wake-ups never reached this conversation. Cause unknown.
- 23 Nov: "great", except the granular Quetzalcoatl textures are lovely at times but at other times get in the way
  and overwhelm the melody. Dense textures need to sit lower than melodic sounds.
- Loudness of the pieces so far: -19 to -24 LUFS integrated, peaks -1 to -4 dBFS, loudness range 8 to 15 LU.
  Fine for listening on the page; quiet next to streaming releases (around -14 LUFS). Pieces chosen for a release
  get mastered then, not every daily piece. Mastering can't fix a texture covering a melody: that's the mix.

## 22 October 2026: first sound-first piece

- Al Hut: calmer than the others, a travelling, train-like rhythm and vibe. Starts with keys and many elements, thins
  to textures and rhythms, goes quiet, then swells again; not sure about that shape but it's nice. Best 2:00 to 3:30.
- The numbers called it "the brightest and noisiest so far"; he hears it as calmer. Second time the measurements and
  his ear disagree: brightness and noisiness don't tell calm from restless. Listening notes lean on his words.
- Images: the drawings so far came from `02_Visual Art/Scans & Notebooks/illustrations_scan` on alhutmusic@gmail.com,
  his earliest drawings, and he isn't sure about using them. Newer work lives elsewhere in `02_Visual Art`
  (e.g. `Paintings & Drawings/scandrawings_new2026`).
- His answer: more noise, but soothing, a calming and melancholic atmosphere. Images: use drawings, including the
  early ones, but don't get stuck in one folder. Runbook now looks across all of `02_Visual Art` (not AI) and skips
  the subfolders used in the last 3 pieces.

## 21 October 2026: archive and stars

- Nothing is ever removed from the page: it is an archive. publish.py no longer drops old pieces.
- No keep/skip labels: Al Hut rates each piece 1 to 5 stars. So far: 21 Oct 5, 19 Oct 4, 20 Oct 2 (for its ending).
- Al Hut: "it really depends on the sound; in this case the synth was annoying. I cannot give clear orders how to do
  things." So no rigid rules. The recorder only has a loose safety net: each piece gets a random limit of 2.5 to 4
  minutes per sound, so nothing runs the whole 5 minutes. Taste is learned from the star ratings over time, not
  written as rules.
- Listeners who stumble on the page can rate too: 1 to 5 stars, once per piece, shown as an average next to
  Al Hut's own stars. Stored in a free Supabase table (tools/ratings.sql); off until the project is set up.

## 21 October 2026: first verdicts

- **21 Oct: keep.** His favourite so far: the transitions and the levels between the sounds work and feel organic.
  (So the near-silent stretch around 1:30 heard as breath, not a flaw.)
- **19 Oct: keep.** Opens with his voice through an effect, builds slowly, then a rhythm comes in, a banging on a
  drum, and it works very well.
- **20 Oct: skip.** Not so much. It was the one Ambient piece with short slices hopping every 4 loops.

Later the same day, more listening:
- **19 Oct** is the darkest so far: creepy, fitting for a ritual or a horror scene.
- **20 Oct** feels too much because the synth (Behringer arpeggio) runs the whole time, but he really likes the ending
  after 4:00. Verdict changed to "keep the ending": excerpts count. A volume can hold fragments, not only whole pieces.

What this teaches:
- The numbers miss what matters: they called 19 Oct "dark and even, no big moves", but he hears a slow build into a
  drum entrance. The listening note has to stay modest, and his ear corrects it.
- He responds to whole sounds meeting and changing level, slow builds, a clear entrance, and contrast, more than
  to chopped slices. Style weights nudged accordingly: Standard 50% (was 40%), whole-file loops 65% (was 50%).
  One week of verdicts will tell us whether that holds.
- One sound running the whole time kills it (20 Oct). Watch for a layer that never leaves; if it keeps happening,
  the recorder should swap out any layer that has played longer than ~2 minutes.
- Mood words like "ritual", "horror", "organic" are better guides for choosing images than brightness numbers.

## 21 October 2026: how it plays, how images are chosen, publishing

**The mixer as a player** (from the first three pieces' loudness arcs):
- Ambient mode writes form on its own: 20 Oct starts quiet, peaks around 3:30, fades. Its strongest mode for finished pieces.
- Standard mode is blunter: on 21 Oct an automatic NEXT MIX landed on a near-silent combination, a hole of about
  a minute (1:30 to 2:30). Breath or flaw: Al Hut's ear decides.
- Ambient fades in slowly, so pieces open quietly for 20 to 30 s.
- Wishes for the app: a seed to replay a piece exactly; a shape control (intro, body, ending); the app saving
  which files played and when.

**Images:** until now they were chosen by the rules alone, before the piece existed, so any match was luck.
From 22 Oct: sound first. Record, measure (tools/analyze.py), write a listening note, then choose the image that
fits it and say why in one line. Another idea for some days: pick the image first and let it choose the sounds.

**Publishing (recommendations):**
- Curate, don't publish the stream. The daily practice is the process; Al Hut's selection is the work.
- Small volumes of 7 to 10 pieces from a month or a season, titled by date and sources
  (e.g. "21.10 · hashday / volcadrum / train air").
- Be open about the making: played by Claude on the Mixer Abo Kalleb, from Al Hut's archive, selected by Al Hut.
- Images small and secondary, or the pairing stated as part of the work, not halfway.

**Agreed:** sound first, then image; a listening note and an image reason on every piece; Al Hut gives each piece
a verdict (keep / maybe / skip); after about 10 keeps, put together a first volume.
