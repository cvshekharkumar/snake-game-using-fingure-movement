🐍 Hand Gesture Controlled Snake Game 🎮
Control the Classic Snake game using your finger gestures via webcam, powered by MediaPipe Hands.
No keyboard — just wave your index finger to steer the snake!

📸 Demo Animation
(Replace with actual GIF/screenshots in your repo)

![Snake Game ✨ Features

🖐 Hand Gesture Control: Index finger moves the snake in 4 directions.

🎵 Background Music: Relaxing flute music while you play.

🔄 Wrap-around Mode: Snake reappears from opposite side.

🐀 Random Food Generation: Catch red blocks to score points.

💀 Self-Collision Detection: Hit yourself and it's game over.

🔁 Restart Button to play again instantly.

📂 Project Structure
text
├── index.html       # Main game & UI structure
├── style.css        # Styling for game & webcam feed
├── script.js        # Game logic & hand tracking
├── flute-music.mp3  # Background music (replace with actual path)
├── docs/demo.gif    # Animation for README (optional)
🕹 How to Play
Allow Webcam Access when prompted.

Point your index finger in front of the camera:

Move left finger → Snake goes right (mirror effect corrected).

Move right finger → Snake goes left.

Move finger upward → Snake goes up.

Move finger downward → Snake goes down.

Eat the red food to grow the snake & score points.

Avoid touching your own tail.

⚙️ Setup Instructions
Clone this repository

bash
git clone https://github.com/yourusername/hand-snake-game.git
cd hand-snake-game
Add the MediaPipe Hands and Camera Utils CDN scripts
(Already included in index.html if you followed this repo)

Place the background music file in the same directory:

text
flute-music-363036.mp3
Open index.html in your browser.

⚠ Make sure to serve with a local web server, not just double-click (because webcam and MediaPipe may require HTTPS/localhost).

bash
# Simple Python server
python -m http.server 8000
# Then go to http://localhost:8000
🛠 Technologies Used
JavaScript Canvas API (for rendering snake game)

MediaPipe Hands (real-time finger tracking)

Web Audio API for background music control

HTML5 Video & getUserMedia for webcam

📽 Example Animation of Gesture Control
(Replace with actual recording of gameplay)

![Gesture Control](docs/gesture.gif Future Improvements

🏆 Add leaderboard with localStorage.

🎨 Snake skins & themes.

📱 Mobile support with camera control.

💡 Tip: Since browser autoplay policy blocks music, click anywhere before starting to enable sound.
