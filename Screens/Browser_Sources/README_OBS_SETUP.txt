═══════════════════════════════════════════════════════════════
   KING KODIAK - PURPLE/BLACK/PINK OBS BROWSER SCREENS
   Setup Guide
═══════════════════════════════════════════════════════════════

WHAT'S INCLUDED:
----------------
SCREENS (Screens/Browser_Sources/):
01_Starting_Soon.html   - Use when stream is about to go live
02_BRB.html             - Be Right Back (short break)
03_Stream_Ending.html   - Use when wrapping up the stream
04_Offline.html         - Optional: for offline/placeholder screen
05_Live.html            - Live stream overlay (webcam + chat layout)

ALERTS (Alerts/Follower/):
Follower_Alert.html     - New follower: username appears, explodes into hearts

COLOR PALETTE:
--------------
• Purple: #6B2D8C, #4A1E6B
• Black:  #0A0A0F, #0D0A12
• Pink:   #E91E8C, #FF1493, #FF69B4

HOW TO ADD TO OBS:
------------------
1. In OBS, add a new source: Sources → + → Browser
2. Name it (e.g., "Starting Soon")
3. Uncheck "Shutdown source when not visible" (optional, keeps it loaded)
4. For "URL", click "Browse" or "Local file"
5. Navigate to and select the HTML file:
   Screens\Browser_Sources\01_Starting_Soon.html
6. Set Width: 1920, Height: 1080 (matches 1080p)
7. Click OK

Repeat for each screen you want (BRB, Stream Ending, Offline).

SCENE SETUP:
------------
Create separate scenes for each state:
• Scene: "Starting Soon"  → Add 01_Starting_Soon.html
• Scene: "BRB"            → Add 02_BRB.html  
• Scene: "Stream Ending"  → Add 03_Stream_Ending.html
• Scene: "Offline"        → Add 04_Offline.html (optional)
• Scene: "Live"           → Game capture + 05_Live.html + Webcam + Chat

LIVE SCENE LAYOUT:
------------------
Layer order (bottom to top):
1. Game capture (full canvas)
2. 05_Live.html (browser source) - adds webcam frame + chat panel styling
3. Webcam - position at bottom-right: X ~1510, Y ~735 (inside the frame)
4. Chat - add Twitch/YouTube chat browser source, position at right: X ~1540, Y ~100

Chat panel area: 360x900px, top-right (60px from top, 30px from right)
Webcam frame area: 380x285px, bottom-right (60px from bottom, 30px from right)

FOLLOWER ALERT SETUP:
---------------------
For StreamElements: Add as Custom Widget, set URL to your Follower_Alert.html
Path: Alerts/Follower/Follower_Alert.html

The alert expects URL params: ?name=Username (StreamElements/Streamlabs usually
pass this automatically). Animation: "New Follower!" + username appears with
letter stagger, holds ~2 sec, then letters explode outward and burst into 24
hearts that scatter. Purple/pink theme.

CUSTOMIZATION:
--------------
You can edit the HTML files in any text editor to:
• Change "King Kodiak" to your name/brand
• Adjust text messages
• Modify animation speed (change values in @keyframes)
• Tweak colors (search for hex codes like #E91E8C)

EFFECTS INCLUDED (powered by Anime.js):
---------------------------------------
• Letter-by-letter stagger animations with elastic easing
• Morphing SVG blob (Starting Soon)
• Floating glowing orbs - smooth Anime.js motion
• Rising particle effects
• Pulsing glowing borders
• Animated loader dots (Starting Soon)
• Spinning timer ring (BRB)
• Fade-in animations for supporting text
• Looping letter reveals every 12-15 seconds

HEADER FONT (DIN 1451 Lt Pro):
--------------------------------
Place your DIN 1451 Lt Pro font file in the Browser_Sources folder. The overlay
looks for: DIN1451LtPro.woff2, DIN1451LtPro.woff, or DIN1451LtPro.ttf
If the font file has a different name, edit the @font-face src in each HTML file.

Requires internet for:
- Anime.js (cdnjs.cloudflare.com)
- Google Fonts (Rajdhani, Sora - fallback)
