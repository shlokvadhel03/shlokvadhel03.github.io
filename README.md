# Shlok Vadhel — Portfolio Site V2

## What changed

- Eight project cards are pre-configured using the video names visible in your screenshot.
- Three cards are WIDESCREEN (16:9): Commercial & Brand Films, Cinematic & Storytelling, Events & Highlights.
- Five cards are VERTICAL (9:16): Social Media & Reels, Motion Graphics & Animation, Creative Editing & VFX, Product & Food Videos, Comedy & Scripted Content.
- Aspect ratios were inferred from the Finder thumbnails; check the original video dimensions. Change `aspect` in content.js if necessary.
- Instead of a portrait, logo, or initials, the site has original HTML/CSS editing illustrations: a timeline, video preview, audio waveform, and film frames.
- The site has hover-to-preview video cards on supported devices, responsive layout, category filters, and click-to-watch video players.
- All text, email, project descriptions, and media paths are in `content.js`.

## IMPORTANT: Your screenshot is not the actual videos

The website contains NO MP4 or MOV files. Those files were not attached to this chat.

### Step 1. Add the files

1. Unzip `Shlok_Vadhel_Portfolio_V2.zip`.
2. Open `Shlok_Portfolio_V2/media`.
3. Copy your eight original MP4/MOV videos from your Mac's media folder into it.
4. Make sure filenames match the list in `media/PUT_MEDIA_HERE.txt` exactly.
5. The Comedy & Scripted filename was cut off in the screenshot, so rename it to `Comedy & Scripted Content.mov` (or edit the corresponding filename in `content.js`).
6. Open `index.html` in Chrome or Safari to preview the site. Click any project to watch it.

Use **plain original video files**, not screenshots of their thumbnails.

### Step 2. Handle MOV files for cross-platform playback

`.mov` files sometimes do not play in Chrome, Android, or on web hosting. The two `.mov` videos in your screenshot are:
- `Comedy & Scripted Content.mov`
- `Events & Highlights.mov`

For reliable playback, export/convert them to **MP4 (H.264 video + AAC audio)**. Name them `Comedy & Scripted Content.mp4` and `Events & Highlights.mp4`. In `content.js`, change the corresponding `video:` line to use `.mp4`.

### Step 3. Add custom thumbnails or images (optional)

Open `content.js`. In any project add `cover: "media/my-thumbnail.jpg"`. This image will appear on the card until clicked, when the video opens. You can also add multiple videos/images to a project using `gallery: ["media/alternate.mp4", "media/still.jpg"]`.

### Step 4. Change project text

Open `content.js` in VS Code or TextEdit set to plain text. You can update titles, roles, descriptions, skills, and email without changing the layout. The descriptions are deliberately general because the screenshot cannot establish the exact work you performed on each video.

### Step 5. Optional showreel

Add `Showreel.mp4` to the media folder. Change `showreelVideo: ""` to `showreelVideo: "media/Showreel.mp4"` in `content.js`. The PLAY SHOWREEL button will appear automatically.

### Step 6. Publish a shareable link

1. Visit https://app.netlify.com/drop
2. Sign in or create a Netlify account.
3. Drag the ENTIRE `Shlok_Portfolio_V2` folder, NOT the ZIP, into the Drop page.
4. Netlify generates a public `https://something.netlify.app` website URL.
5. When you make changes, redeploy the updated folder to the same Netlify site.

**Important:** Manual drag-and-drop deploys are better for small sites. A full package of eight MP4s may be too large and may hit individual file size limits. For large videos, upload to Vimeo/YouTube and use embeds instead. If hosting videos separately, add `embed: "https://www.youtube.com/embed/VIDEO_ID"` to the project in `content.js` and set `video: ""`.

### Final verification checklist

- Check all 8 project cards and video playback in Chrome and Safari.
- Check 16:9 cards and 9:16 cards on a phone, including sound.
- Fix any MOV playback problems with MP4 exports.
- Verify contact email, About text, portfolio experience, and education details.
- Remove any project you don't want to show before publishing.
- Do not publish until every video intended for display is present.

No account login, database, or subscription is needed to preview it locally. It is a static website: update media/content.js and redeploy when you want to change it.
