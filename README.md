# Relay: one idea in, a whole AI system out

A kiosk demo for the Runpod booth. A visitor types a one-line startup idea. A language model screens it, plans the work, writes a launch kit, and calls an image model and a voice model in parallel. A live diagram lights up each model as it works and shows the time and cost of every call.

The point it makes: text drives the work, and the other modalities are tools that text calls. Every model is a Runpod Public Endpoint, so there's nothing to deploy and nothing idling between visitors.

| Step | Model | Endpoint |
| --- | --- | --- |
| 1. Safety check | GLM-5.3 (plus a local word list) | `b1dd8hy2hqo1nb` |
| 2. Director streams the launch kit | Kimi K3.1 Pro Highspeed (reasoning off) | `moonshot-kimi` |
| 3a. Image, started mid-stream | Pruna P-Image | `p-image-t2i` |
| 3b. Voice, started mid-stream | Chatterbox Turbo | `chatterbox-turbo` |

A full run takes about 8-9 seconds, and text starts appearing within about 2 seconds (measured with Kimi on 2026-11-24).

## Run it

```bash
cd runpod-booth-relay
cp .env.example .env            # paste your RUNPOD_API_KEY
uv venv && uv pip install -r requirements.txt
.venv/bin/python app.py         # http://localhost:8000
```

Open http://localhost:8000 and go full screen. It's laid out for a 1920×1080 booth display, and the launch kit scales down to fit smaller laptop windows. Chrome is the safest choice for the booth; Safari works but is stricter about sound.

## iPad, phones, and the web

The page adapts to the screen:

- iPad in landscape, laptops, and booth TVs get the two-column layout.
- iPad in portrait, phones, and narrow browser windows get one column with the image first, straight under the input, so visitors see the result without scrolling.

To run it on an iPad as a kiosk, open it in Safari, tap Share, then "Add to Home Screen". Launched from the home screen icon, it runs full screen with no Safari toolbar. For a locked-down kiosk, turn on Guided Access (Settings, Accessibility, Guided Access) and triple-click the side button to start it. The iPad has to reach the machine running `app.py`, so use that machine's local network address (for example `http://192.168.1.20:8000`) rather than `localhost`.

### Several iPads at once

Two or three iPads can share one server. Each visitor's run is independent, the replays are shared, and every iPad refreshes the booth-wide "made today" counter every 20 seconds. Set `BOOTH_TZ` in `.env` (for example `America/Los_Angeles`) so the counter resets at local midnight; a Runpod pod runs on UTC.

For each iPad:

1. Settings, Display & Brightness, Auto-Lock: Never, so the screen stays on.
2. Settings, Apps, Safari, AutoFill: turn off Contact Info and Credit Cards, so the raffle form doesn't suggest the previous visitor's details.
3. Open the URL in Safari, tap Share, then "Add to Home Screen", and launch it from that icon.
4. Turn on Guided Access (Settings, Accessibility, Guided Access) and triple-click the side button to lock the iPad to the demo.
5. Tap once so the iPad allows sound, then turn the volume to a level that doesn't drown out the iPad next to it.

Before putting it on a public website, add rate limiting: every run spends your Runpod API credit, and the booth version has no per-visitor limit.

## Booth day checklist

1. Start the server and open the page in full screen. Click once anywhere so the browser allows sound.
2. Run 3 or 4 ideas yourself. This warms up the models and fills the replay loop.
3. Check the speakers. Captions highlight word by word as the voice plays, so the demo still works on a loud floor.
4. Walk away for a minute and confirm attract mode starts replaying past runs.
5. Optional: set `KEEP_WARM_MINUTES=4` in `.env` so the models stay warm during quiet stretches. Each ping costs about $0.01, so at most about $0.15 an hour.

## What visitors see

- Type an idea, or tap a suggestion to fill the box, edit it if you like, and tap "Launch it". The launch kit streams in: name, tagline, what, who, why now, and a "Built on Runpod" line using real product names.
- The hero image fades in and the voiceover plays with live captions.
- The system diagram shows each model call with its time and cost, plus the run's total (about 1.7 cents).
- A counter shows how many launch kits the booth has made today.

## Attract mode

After 60 seconds with no one typing, the screen replays a launch kit from earlier, with a "Replay" banner. Replays are muted unless you add `?attractAudio=1` to the URL. Any key or tap returns to the live screen. A finished live run stays up for 75 seconds first.

Every clean run is saved to `runs/` with its image and audio downloaded locally (the last 40 are kept), so replays keep working even if the venue Wi-Fi drops. If the Wi-Fi does go down, the replays still make the booth look alive while you sort it out.

## Replay screen

Open `/replays` (for example `https://<your-host>/replays`) on a booth TV or monitor that nobody touches. It loops saved launch kits right away, with no input box and no raffle button, and shows each kit's original idea above it. New runs from the iPads join the loop as they're made. Replays are muted; add `?attractAudio=1` for sound.

## Safety

The screen is public, so every idea goes through two checks before anything appears:

1. A word list in `blocklist.txt`, matched instantly. Add anything you see at the booth; it's one word per line.
2. A GLM-5.3 check for sexual content, hate, harassment, violence, drugs, politics, religion, and real named people. It takes about a second and runs alongside the director, so it barely adds time.

If either check fails, the visitor sees "Let's keep it booth-friendly" and nothing generated is shown. The director is also told to avoid real brands, real people, and claims about prices or customers. If the model check is slow (over 6 seconds), the run goes ahead on the word list alone, and the diagram says so.

If something inappropriate still gets saved, open the page with `?staff=1` while it's on screen and press "remove from replays".

## Staff controls

Add `?staff=1` to the URL for a small panel in the corner:

If `STAFF_PASSWORD` is set in `.env`, the page asks for it first (once per browser tab), and the server refuses to remove replays or switch the director model without it. Set it whenever the page is on a public URL. Visitors can still run launch kits without it.

- Switch the director between Kimi K3.1 Pro Highspeed (the default) and GLM-5.3. To change the default, set `DEFAULT_BRAIN=glm` in `.env`.

Kimi runs with reasoning turned off (`thinking: disabled`). With reasoning on, it spent all its tokens thinking, wrote no launch kit, and the stream ended in an error (tested 2026-11-24). Kimi also sometimes ends a finished stream with "Error decoding stream response". If the whole kit already arrived, the app counts the run as a success.
- "attract now" starts the replay loop right away.
- "remove from replays" deletes the run on screen from the loop.
- "unlock raffle" unlocks the raffle button without a run, for when the models are down.
- Press Esc during a run to cancel it.

## Next step line

A line under the system diagram points visitors somewhere after their run. It brightens when a run finishes. Set it in `.env` and restart the server:

```
NEXT_STEP=Your call to action here.
NEXT_STEP_LINK=runpod.io/your-short-link
```

`NEXT_STEP_LINK` is optional and shows as plain text on the right. Remove `NEXT_STEP` to hide the line. Check the wording with product marketing before the show.

## Raffle button

An "Enter the raffle" button in the header opens the raffle form (a HubSpot form) full screen on the kiosk, with a big "← Back to the demo" button. Next to the form is a QR code that opens the same form on the visitor's phone. On iPad in portrait and on phones, the QR code is hidden because the visitor is already holding the device. Set it in `.env` and restart the server:

```
RAFFLE_URL=https://ecykq.share.hsforms.com/28H-52EeURAS615JgPYYbTA
RAFFLE_TEXT=Scan to fill in the form on your own phone.
```

`RAFFLE_TEXT` is optional. Remove `RAFFLE_URL` to hide the button.

The raffle button is locked (grey, with a 🔒) until the visitor finishes a launch kit of their own. Tapping it while locked shows "Launch an idea first" and nudges the input box. A run blocked by the safety check, or one that fails before writing anything, doesn't unlock it, and replays never do. It locks again when the raffle panel closes or attract mode starts, so each new visitor has to try the demo first. If the models are down, staff can tap "unlock raffle" in the staff panel, or set `RAFFLE_REQUIRE_RUN=0` in `.env` to turn the lock off.

This only gates the button on the kiosk. Anyone who has the form link, or scans the QR code, can still enter.

- The form loads fresh each time it opens and is cleared when it closes, so the next visitor never sees the last entry.
- With a HubSpot share link (`https://<id>.share.hsforms.com/2<form>`), the page works out the account and form IDs from the link and embeds the form with HubSpot's own script. That script says when the form has drawn, so a "Loading the raffle form…" cover stays up until then. If it hasn't drawn after 8 seconds, the form is rebuilt (up to 3 tries, each waiting longer). If it still won't load, the panel says so and shows a "Try again" button next to the QR code, instead of a blank panel. Other links are shown in a plain iframe without these checks.
- After a visitor submits, HubSpot's thank-you message shows for 10 seconds, then the panel goes back to the demo.
- The panel closes with the Back button or Esc, and on its own after 3 minutes with no taps. This page can't see typing inside the form, so the timeout is long. Attract mode waits while the panel is open.
- Turn off the browser's autofill on the kiosk (Chrome: Settings, Autofill and passwords) so it doesn't suggest the previous visitor's name and email.

Other URL options: `?idle=30000` (attract after 30s), `?hold=60000` (keep a finished run up for 60s).

## Reliability

- Every step has a time limit: 45s for the director, 30s for the image, 20s for the voice, 6s for the safety check. A stalled step is marked in the diagram instead of hanging the screen.
- The fonts (Inter, JetBrains Mono) and the official Runpod logo are bundled locally.

## Costs (measured)

About 1.7 cents per run: $0.005 for the image, about $0.007 for the voiceover, about $0.005 for the Kimi director, and about $0.0001 for the GLM-5.3 safety check. A busy show day of 500 runs costs about $8.50. With GLM-5.3 as the director instead, a run costs about 1.3 cents. A voice retry adds about $0.007 when it happens.

## How it works

`app.py` points the OpenAI SDK at Runpod and streams one director call:

1. The safety check and the director start together. Nothing the director writes is shown, and no other model is started, until the check passes.
2. The director writes labelled lines: `NAME`, then `IMAGE` and `VOICEOVER` (its instructions to the other models), then the kit itself.
3. The moment the `IMAGE` line is complete (about 2s in), the server starts the image model. The moment `VOICEOVER` is complete (about 3s in), it starts the voice model. The director keeps writing the kit while both run, so three models work at once.
4. Each model runs once per visitor with a time limit. If the director never writes one of the lines, the server starts that model itself and labels it "fallback".

`static/index.html` is a single file with no build step.

## Voice reliability

Chatterbox Turbo usually answers in 2-7 seconds, but in testing it occasionally stalled for 30 seconds or more. So:

- If it hasn't answered in 8 seconds, the server sends the same request again and uses whichever finishes first. The diagram shows "retried".
- If neither answers within 20 seconds, the browser reads the script aloud with its built-in voice, and the diagram says "browser voice instead".
- MiniMax Speech 02 HD was tested as a backup and took 31-38 seconds, so it isn't used.

Safari only allows sound after a tap. The page unlocks audio on the visitor's first tap or keypress. If playback is still blocked, a "Play voiceover" button appears instead of silence. Replays in attract mode stay muted unless you add `?attractAudio=1`.

## The 30-second talk track

> "Type any idea. A language model on Runpod screens it, then starts writing your launch kit. As soon as it has written the brief for the image and the script for the voiceover, those models start too, while it keeps writing. The diagram shows every call: which model, how long, what it cost. Four model calls, under two cents, under ten seconds, nothing deployed. It's the same OpenAI SDK you already use, pointed at a Runpod URL."
