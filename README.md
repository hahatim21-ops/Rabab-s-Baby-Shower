# Baby in Bloom – invitation site

Static site, no build step. Deploy the folder as-is on Vercel.

| File | What it is |
|---|---|
| `index.html` | The whole page: intro, timed text, end card |
| `invite.mp4` | Edited film, 1080×1920, 30 fps (smooth on 60/120 Hz phones), silent, 28 s: short wait before the gate opens, original (slower) speed with motion-interpolated in-between frames, pram shot held still, balloon rises and eases to a stop, Gemini sparkle removed |
| `poster.jpg` | First frame of the film (closed gate), shown before "Tap to open" |
| `end.jpg` | Last frame (balloon), used as the blurred background after the film ends |
| `og.jpg` | 1200×630 link preview for WhatsApp |
| `song.mp3` | Lavender's Blue (Dilly Dilly) instrumental, starting 0:11 into the track, 1.5 s fade-out for a smooth loop |
| `invite.ics` | Calendar file for iPhone/iPad (all-day, 9 Jan 2027) |
| `vercel.json` | Cache headers for the media |

## Text timing (seconds in invite.mp4)

| Text | Shows | Scene |
|---|---|---|
| A LITTLE ONE IS BLOOMING! | 3.4 – 7.2 | right after the gates open |
| The Dhorajiwalas … Baby in Bloom | 7.9 – 17.6 | walking to the fountain |
| Majlis & Mithi Shitabi · date · Lunch | 18.3 – 22.6 | sky + pram |
| Venue + "Scroll down" | 25.1 → stays | balloon (after it has risen) |

After the film, the page scrolls to a details section (When / Where / RSVP, WhatsApp, Call, Maps, Calendar, Replay).

Change the `data-a` / `data-b` attributes on each `.cap` and `CARD_AT` in the script to retime.
Captions never overlap each other: each one fades out before the next fades in.
The venue text sits on a soft fade below the balloon's basket; on very small stages (phones held sideways) it switches to a compact layout.
