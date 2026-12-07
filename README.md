# Baby in Bloom – invitation site

Static site, no build step. Deploy the folder as-is on Vercel.

| File | What it is |
|---|---|
| `index.html` | The whole page: intro, timed text, end card |
| `invite.mp4` | Edited film, 24 fps, silent, 28 s: short wait before the gate opens, original (slower) speed after it opens, pram shot held still (no zoom), balloon rises and eases to a stop, Gemini sparkle removed |
| `poster.jpg` | First frame of the film (closed gate), shown before "Tap to open" |
| `end.jpg` | Last frame (balloon), used as the blurred background after the film ends |
| `og.jpg` | 1200×630 link preview for WhatsApp |
| `song.mp3` | **Add this yourself** – Lavender's Blue (Dilly Dilly). Until it exists, the page plays silently and hides the mute button |
| `vercel.json` | Cache headers for the media |

## Text timing (seconds in invite.mp4)

| Text | Shows | Scene |
|---|---|---|
| A LITTLE ONE IS BLOOMING! | 1.4 – 6.8 | gate opens |
| The Dhorajiwalas … Baby in Bloom | 7.5 – 17.0 | walking to the fountain |
| Majlis & Mithi Shitabi · date · Lunch | 17.7 – 22.6 | sky + pram |
| Venue card (address, RSVP, Call/WhatsApp/Replay) | 25.0 → stays | balloon (after it has risen) |

Change the `data-a` / `data-b` attributes on each `.cap` and `CARD_AT` in the script to retime.
Captions never overlap each other: each one fades out before the next fades in.
The end card is sized so its top stays below the balloon's basket on every phone from 9:16 up.
