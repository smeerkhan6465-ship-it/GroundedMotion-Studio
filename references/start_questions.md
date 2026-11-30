# The start questions (sent once, in one message, after the setup check passes)

Send this message as it is: fill in nothing, keep the defaults visible. The user may be a complete beginner, so the
wording stays plain and every question has a default they can accept by writing "default" or skipping it.
Answer anything they ask back before moving on.

---

> Setup is ready (everything runs right here, nothing to install). Now a few questions, all at once, so I can plan your reel. Reply in one message.
> Skip any question to keep its **default**.
>
> 1. **Topic:** what is the reel about, in one line? (e.g. "Is it bad to drink chai right after food?")
> 2. **What do you have right now?**
>    a) just the topic (I'll write the script for you)
>    b) a written script (paste it)
>    c) a recorded voice-over (upload the file here; WAV works everywhere, m4a / mp3 work when the check said so)
> 3. **Length:** 30 s, **45 s** (default), 60 s or 90 s. If you already recorded the voice, the reel takes its length.
> 4. **Language:** **Hinglish** (default), Hindi or English.
> 5. **Facts and numbers:** any number you want on screen, with where it comes from (a survey, study or news link).
>    Default: I suggest facts and show you the source before using them. A number with no real source gets no source card.
> 6. **Images:** can you make images in a free tool like ChatGPT or Gemini and save them to a folder?
>    **yes** (default) / no (then I use only the images we already have and drawings made in code, and some scenes get simpler)
> 7. **Music:** **a quiet code-made bed** (default: dark under the problem, calm from the fix), your own two tracks
>    (one dark, one calm: upload them), or no music (sound effects only)
> 8. **Ending line:** your channel or page name for the last line (e.g. "Follow @yourpage" or "Subscribe to <channel>"). Default: no ending line.
> 9. **Name:** a short name for the reel (default: the topic in 2–3 words). The finished MP4 is a file you download from this chat.

---

## After the answers

1. **Restate in 3–4 lines** what you understood (topic, what they have, length, language, images yes/no, music, folder).
   Don't ask again for anything they already answered; for anything unclear, use its default and say so.
2. **Create the reel folder:** `python3 scripts/new_reel.py mm_reels/<name>_v1 <length>`, then fill `PROGRESS.md` with the answers.
3. **Branch on question 2:**

| They have | Next |
|---|---|
| **a) topic only** | Write the script (`references/script_writing.md`, `templates/SCRIPT_TEMPLATE.md`), sized to the length, in their language. Mark the first "Fix" line (the music switches there). Show it, take changes, then ask them to record it (how-to below). |
| **b) a script** | Check it against `references/script_writing.md` (opening pain, length in words, a clear Fix line). Suggest fixes; don't rewrite their voice. Then ask them to record it. |
| **c) a voice-over** | Copy it into `<reel>/assets/audio/` (keep its format; if the check found no ffmpeg / PyAV and it is not a WAV, ask for a WAV). Go to SKILL.md Workflow step 2. |

### How to record (send this to a beginner who has no recording yet)
> Record it on your phone in a quiet room (a closet or under a blanket is great), phone about 15 cm from your mouth,
> one line at a time with a small pause between lines. If you stumble, just say the line again: send me the file and
> I'll use it as is. Upload it right here in the chat (WAV is safest; m4a / mp3 are fine when the check said so).

The skill never makes the voice with AI or clones a voice. A real voice is the point of the style. (Polishing the
recording, e.g. noise removal, is a separate step: ask first.)

### If they answered "no" to images (question 6)
Use only `assets/library/` and code-drawn things. In the beat sheet, mark which beats changed because an image was
missing, so they can add images later if they want.
