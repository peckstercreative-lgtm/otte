HANUMAN TREASURE HUNT AR - STARTER PROJECT
Created for Jay / Peckster Creative

CUSTOMER FLOW
1. Customer scans your QR code with normal phone camera.
2. Browser opens this AR page.
3. Customer taps Start AR and allows camera.
4. Customer points camera at the printed treasure hunt page.
5. Message appears: YES! YOU FOUND THE GADA!
6. Video pops up on the page.

WHAT YOU NEED TO REPLACE
Open the assets folder and replace/add these two files:

1. target.mind
   - Create this from your full A4 artwork/page using the MindAR compiler.
   - Compiler URL:
     https://hiukim.github.io/mind-ar-js-doc/tools/compile/
   - Upload your full page image.
   - Press Start.
   - Download the .mind file.
   - Rename it exactly:
     target.mind
   - Put it inside:
     assets/target.mind

2. hanuman-video.mp4
   - Your reward video.
   - Rename it exactly:
     hanuman-video.mp4
   - Put it inside:
     assets/hanuman-video.mp4

IMPORTANT FIRST VERSION
Use the FULL A4 page as the AR target first.
Do not use only the tiny hidden gada for your first test.
Full-page tracking is much more stable.

HOW TO UPLOAD TO NETLIFY
1. Go to https://app.netlify.com/drop
2. Drag and drop the full hanuman-ar-starter folder.
3. Netlify gives you a public HTTPS link.
4. Open the link on your phone.
5. Tap Start AR and allow camera.
6. Point camera at the printed page.

HOW TO MAKE QR CODE
1. Copy your Netlify link.
2. Use any QR code generator.
3. Put the QR code on your instruction page or bottom corner.
4. Customer scans QR with normal camera.

CUSTOMER INSTRUCTION TEXT
Find the hidden gada.
Scan the QR code and point your camera at the page to reveal the magic video.

TROUBLESHOOTING
- If camera does not open: make sure you are using HTTPS, not a local file.
- If video does not play with sound: tap the Tap for Sound button.
- If target is not detected: use brighter lighting and hold phone steady.
- If tracking is weak: use the full page as the target, with clear details and contrast.
