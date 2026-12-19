SHADOW OF THE MONARCH — Android browser prototype

FILES
- index.html: entry page
- orientation.html: landscape check
- intro.html: plays assets/intro.mp4
- title.html: title screen
- game.html: playable Three.js cosmic realm

RUN ON ANDROID (Termux)
1. Keep the folder in shared storage, for example:
   ~/storage/shared/Download/shadow_of_the_monarch
2. Put your cinematic video at:
   assets/intro.mp4
   (The provided game still works without it; the intro page shows a fallback.)
3. In Termux:
   cd ~/storage/shared/Download/shadow_of_the_monarch
   python -m http.server 8000
4. Open Chrome:
   http://localhost:8000/index.html

If port 8000 is already in use, use:
   python -m http.server 8080
and open http://localhost:8080/index.html

CONTROLS
- Touch: left joystick to move, JUMP button to jump
- Keyboard: WASD / arrow keys, Space to jump
- Collect all 8 glowing fragments.

NOTES
- Internet is required for the Three.js module loaded from jsDelivr.
- This is a browser game prototype, not an APK yet.
- The ZIP does not include your 135 MB intro video. Copy your existing intro.mp4 into assets/.
