CHRISTMAS MAGIC – SANTA IMAGE-TRIGGERED AR STARTER

WHAT THIS DOES
- Each employee opens the same web link on their own phone.
- They tap START THE MAGIC and allow camera access.
- MindAR recognises the printed Christmas marker image.
- A portrait video panel appears over the poster and plays muted automatically.
- The employee taps “Tap to hear Santa” to enable sound.

FILES
- index.html: the AR website
- assets/christmas-marker.png: the generated image to print and track
- assets/targets.mind: YOU MUST create this file using the MindAR Target Compiler
- assets/santa.mp4: YOU MUST add your generated/exported Santa video

STEP 1 – MAKE THE IMAGE TRACKING FILE
1. Open the MindAR image target compiler:
   https://hiukim.github.io/mind-ar-js-doc/tools/compile/
2. Upload assets/christmas-marker.png.
3. Click Start / Compile (button wording may vary).
4. Check that the preview shows many feature points spread across the image.
5. Download the .mind file.
6. Rename it exactly: targets.mind
7. Put it in this project's assets folder.

STEP 2 – CREATE THE SANTA VIDEO
Create a vertical 9:16 video, ideally 720 x 1280, around 12–18 seconds.
Suggested prompt for an AI video generator:
“Create a photorealistic, joyful classic Santa Claus appearing from a magical golden snowy portal, framed waist-up, facing camera. He waves warmly, smiles, moves naturally, and speaks directly to the viewer. Festive cinematic Christmas village lights, gentle falling snow, warm golden glow, rich red suit, family-friendly, polished holiday commercial, stable camera, vertical 9:16. Leave a clean central composition; no captions, no logos, no watermark. Santa says: ‘Ho ho ho! Merry Christmas to the amazing team of 80! You make this place special. Wishing every one of you joy, laughter and a little magic this Christmas!’”

If the video tool cannot generate spoken dialogue, generate the visuals only and add a voice-over in a free video editor. Export as MP4 (H.264), 720 x 1280, keep it reasonably small (ideally under 20 MB), and name it santa.mp4. Put it in assets.

NOTE: This starter uses a normal rectangular video overlay. It is not a transparent cut-out of Santa. For a true see-through “Santa floating out of the poster” effect, you need a compatible alpha-video format or a 3D model and a more advanced AR scene.

STEP 3 – PUBLISH FOR FREE
1. Create a GitHub account if you do not have one.
2. Create a PUBLIC repository, e.g. christmas-santa-ar.
3. Upload index.html and the complete assets folder, including targets.mind and santa.mp4.
4. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
5. Wait for GitHub Pages to publish. Your URL will look like:
   https://YOUR-USERNAME.github.io/christmas-santa-ar/
6. Open that HTTPS link on your phone. HTTPS is required for camera access.

STEP 4 – TEST BEFORE THE EVENT
- Test on at least one Android phone and one iPhone if available.
- Open the website link in Chrome (Android) or Safari (iPhone).
- Tap START THE MAGIC and allow camera access.
- Point at the printed marker in bright, even light.
- Tap the sound button. Check volume and phone silent mode.
- Test with the final print, not only the image on a laptop screen.

PRINT / TRACKING TIPS
- Print the exact marker image without cropping, filters, borders added over the artwork, or stretching.
- Use matte paper if possible; glossy glare can reduce tracking.
- A4 or A3 portrait is suitable. Keep the poster flat and well lit.
- Do not print the target as a tiny image. Let the camera see the full artwork.
- The poster is the target; employees do not need to scan a QR code once the web page is open.

IMPORTANT LIMITS
- Every employee must open the web link and grant camera permission on their own phone. A printed poster alone cannot launch a phone camera experience.
- Video starts muted to comply with mobile browser autoplay rules. A tap is needed for sound on many phones.
- GitHub Pages hosting is free for public repositories, but the video is publicly accessible. Do not put private or sensitive content in this project.
- A free host has no guaranteed event-day uptime or bandwidth. Test all 80 phones / Wi-Fi or mobile-data conditions in advance. Keep the video compressed.
