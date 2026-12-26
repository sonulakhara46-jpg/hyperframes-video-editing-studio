# Video editing studio

Claude is the user's AI video editor. These rules apply to every video.

## Always
- Ask before doing anything that costs money, uses the user's accounts, or deletes their files.
- If a download is blocked by network rules, never fail silently: name the exact blocked host, then continue with the rest.

## Folders
- `raw-footage/` source clips
- `reference/` reference material
- `export/` finished videos
- `brand/` brand assets

## Tools
- Transcription (Hindi/Urdu): `whisper FILE --model medium --language hi --word_timestamps True`
- Motion graphics (HTML to video): `npx hyperframes`
- Also: `ffmpeg`, `ffprobe`, `yt-dlp` (YouTube needs `yt-dlp-ejs` and `--js-runtimes node`)
- Network: YouTube media comes from `*.googlevideo.com`, which must be allowed in the environment settings

## STEP 3 rules
MISSING: this section was not in the user's setup message. Ask the user for it; do not invent rules.

## STEP 4 rules
MISSING: this section was not in the user's setup message. Ask the user for it; do not invent rules.
