# 🎨 Color Memory Pro - Enhanced Edition

A modern, responsive color memory game that tests your ability to remember and recreate colors. Built with pure HTML, CSS, and JavaScript.

## 🎮 Game Features

### Core Gameplay
- **Color Memory Challenge**: Memorize a color and recreate it using HSL sliders
- **5 Rounds**: Test your skills across multiple rounds
- **Scoring System**: Get scored based on accuracy in Hue, Saturation, and Lightness
- **Real-time Feedback**: See your color guess update as you adjust sliders

### Enhanced Features
- **3 Difficulty Levels**: 
  - Easy (5 seconds memorization time)
  - Medium (3 seconds memorization time) 
  - Hard (1.5 seconds memorization time)
- **Persistent Leaderboard**: Top 10 scores saved locally
- **Best Score Tracking**: Personal best score display
- **Keyboard Shortcuts**: 
  - `Enter` - Submit guess
  - `R` - Reset sliders
  - `N` - New game

### Design Features
- **Modern UI**: Glassmorphism design with gradient backgrounds
- **Responsive Design**: Optimized for desktop, tablet, and mobile
- **Touch-Friendly**: Enhanced controls for touch devices
- **Smooth Animations**: Professional transitions and micro-interactions
- **Dark Theme**: Easy on the eyes with modern color scheme

## 🚀 How to Play

1. **Memorize**: A color will be displayed for a few seconds (based on difficulty)
2. **Recreate**: Use the HSL sliders to match the memorized color
3. **Submit**: Click submit or press Enter to check your accuracy
4. **Score**: Get points based on how close you are to the original color
5. **Repeat**: Complete 5 rounds and see your final score

## 📱 Mobile Responsive

The game is fully responsive and works seamlessly on:
- Desktop computers
- Tablets (iPad, etc.)
- Mobile phones (iOS and Android)
- Touch devices with optimized controls

## 🛠️ Technologies Used

- **HTML5**: Semantic markup and structure
- **CSS3**: Modern styling with animations and transitions
- **Vanilla JavaScript**: No frameworks required
- **LocalStorage**: For persistent score tracking

## 🎯 Scoring System

Your score is calculated based on the difference between your guess and the target color:

- **Hue Score**: Based on color wheel accuracy (0-360°)
- **Saturation Score**: Based on color intensity (0-100%)
- **Lightness Score**: Based on color brightness (0-100%)
- **Round Score**: Average of all three components

Scores are saved locally and displayed in the leaderboard.

## 🌐 Live Demo

You can play the game live at: [GitHub Pages URL will be available after deployment]

## 📦 Installation & Setup

### Local Setup
1. Clone or download this repository
2. Open `index.html` in your web browser
3. Start playing!

### Server Setup (Optional)
For local development with a server:
```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## 🚀 Deployment

This project is designed for easy deployment on any static hosting service:

### GitHub Pages
1. Push to a GitHub repository
2. Enable GitHub Pages in repository settings
3. Select source branch (usually `main` or `gh-pages`)
4. Your game will be live at `https://username.github.io/repository-name`

### Other Hosting Options
- **Netlify**: Drag and drop the folder
- **Vercel**: Connect your GitHub repository
- **Firebase Hosting**: Use Firebase CLI
- **Surge.sh**: Quick single-command deployment

## 🎮 Controls

### Mouse/Touch
- Click and drag sliders to adjust color values
- Click buttons to navigate and submit
- Touch-friendly on mobile devices

### Keyboard Shortcuts
- `Enter`: Submit your color guess
- `R`: Reset all sliders to default values
- `N`: Start a new game (when game is over)

## 🏆 Leaderboard

- Top 10 scores are automatically saved
- Scores include difficulty level information
- Persistent across browser sessions
- Can be cleared from the leaderboard view

## 🎨 Customization

### Difficulty Settings
You can modify the memorization time in the JavaScript:
```javascript
const difficultySettings = {
    easy: { time: 5000, label: 'Easy (5s)' },
    medium: { time: 3000, label: 'Medium (3s)' },
    hard: { time: 1500, label: 'Hard (1.5s)' }
};
```

### Color Themes
Modify the CSS variables to change the game's appearance:
```css
body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

## 🐛 Known Issues & Fixes

- **Slider appearance**: Added `appearance: none` for cross-browser compatibility
- **Touch controls**: Enhanced for mobile devices
- **Responsive layout**: Tested on various screen sizes

## 🤝 Contributing

Feel free to contribute to this project:

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test on multiple devices
5. Submit a pull request

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🙏 Acknowledgments

- Built with modern web standards
- Inspired by color memory training games
- Optimized for accessibility and performance

---

**Enjoy the game! 🎨✨**
