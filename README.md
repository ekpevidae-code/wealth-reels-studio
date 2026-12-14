# Wealth Reels Studio

An open-source, cloud-rendered workflow for original financial-education Facebook Reels.

## First video

**Why do some people build wealth?** A 45-second vertical explainer about spending, assets and investment risk.

## Render from a phone

1. Open the repository's **Actions** tab.
2. Select **Render Facebook Reel**.
3. Tap **Run workflow**, then confirm **Run workflow**.
4. Open the completed run.
5. Download the `wealth-reel-assets-mp4` artifact and extract the MP4.

The workflow uses GitHub Actions, HyperFrames, FFmpeg and an open-source English text-to-speech voice. The first voice is a basic synthetic placeholder; it can be upgraded after the rendering pipeline is verified.

## Edit the next episode

Replace `content/narration.txt` and update `index.html`. A push to either path starts a new render.

## Editorial rules

- Explain financial concepts; do not promise profits or guaranteed wealth.
- Fact-check figures and claims before publishing.
- Use original scripts and visuals.
- Add only music and media that are original or properly licensed.
- This is educational content, not personal financial advice.

## Output

1080 × 1920 portrait MP4, 30 fps, with narration.
