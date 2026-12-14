BIRTHDAY GIFT VAULT — QUICK SETUP

1. Keep index.html at the top level of your website.
2. Put these files inside the assets folder:
   - gift1.mp4  (video for gift code 1)
   - gift2.mp4  (video for gift code 2)
   - gift.apk   (APK revealed after gift 1 video)
3. Open index.html and find the CONFIG object near the bottom.
   Replace:
   - PASTE_YOUR_URL_HERE
   - PASTE_YOUR_INSTRUCTIONS_HERE
   - PASTE_YOUR_AMAZON_SENTENCE_HERE
   - PASTE_YOUR_AMAZON_INSTRUCTIONS_HERE
4. Upload the folder contents to GitHub Pages or another static host.

CODES (already configured in index.html):
Website entry: ************
Gift 1: *******************
Gift 2: *******************
Gift 3: *******************

NOTES
- The first opening shows a birthday animation. Sound is opt-in through the speaker control because browsers block autoplay audio.
- Videos must be MP4 for broad browser support.
- This is a front-end surprise gate, not secure authentication: someone with access to the page source can inspect codes and asset paths.
- For safety, only distribute an APK you trust and have scanned. Browsers may show a download warning.
