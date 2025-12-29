# 🦇 Batman Habit Tracker

A dark-themed habit tracker inspired by Gotham City and the Dark Knight. Track your daily habits, maintain streaks, and build consistency in style. Transform from Bruce Wayne to Batman as you level up through consistent habit tracking!

![Batman Habit Tracker](https://img.shields.io/badge/Batman-Habit%20Tracker-yellow?style=for-the-badge&logo=batman)

## ✨ Features

- ✅ **Add/Delete Habits** - Create and manage your habits
- 📅 **Daily Tracking** - Mark habits as complete for any day
- 🔥 **Streak Tracking** - See your current and longest streaks
- 📊 **Calendar View** - Visual calendar showing your completion history
- 🎮 **Level System** - Progress from Bruce Wayne to Batman with XP rewards
- 💾 **Local Storage** - All data saved locally in your browser
- 🎨 **Batman Theme** - Dark, sleek UI with Gotham City aesthetics
- 📱 **Responsive Design** - Works perfectly on desktop and mobile

## Getting Started

### Prerequisites

- Node.js (v16 or higher)
- npm or yarn

### Installation

1. Install dependencies:
```bash
npm install
```

2. Start the development server:
```bash
npm run dev
```

3. Open your browser and navigate to `http://localhost:5173`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

## 🚀 Deployment

### Deploy to Vercel (Recommended)

1. Push your code to GitHub
2. Go to [Vercel](https://vercel.com)
3. Import your GitHub repository
4. Vercel will automatically detect Vite and deploy

### Deploy to Netlify

1. Push your code to GitHub
2. Go to [Netlify](https://netlify.com)
3. Import your GitHub repository
4. Build settings:
   - Build command: `npm run build`
   - Publish directory: `dist`

### Deploy to GitHub Pages

1. Install gh-pages: `npm install --save-dev gh-pages`
2. Add to package.json scripts:
   ```json
   "deploy": "npm run build && gh-pages -d dist"
   ```
3. Run: `npm run deploy`

## 🛠️ Tech Stack

- **React 18** - UI framework
- **Vite** - Build tool and dev server
- **CSS3** - Custom Batman-themed styling
- **LocalStorage API** - Data persistence

## 📦 Project Structure

```
batman-habit-tracker/
├── src/
│   ├── components/      # React components
│   │   ├── Header.jsx
│   │   ├── HabitForm.jsx
│   │   ├── HabitList.jsx
│   │   ├── HabitCard.jsx
│   │   └── LevelDisplay.jsx
│   ├── utils/           # Utility functions
│   │   └── levelSystem.js
│   ├── App.jsx          # Main app component
│   ├── main.jsx         # Entry point
│   └── index.css        # Global styles
├── public/              # Static assets
├── index.html           # HTML template
└── package.json         # Dependencies
```

## 🎯 Level System

Progress through 8 levels:
1. **Bruce Wayne** (0 XP) - The Beginning
2. **Training Begins** (100 XP) - Learning the Ropes
3. **The Vigilante** (250 XP) - Protecting the Night
4. **The Dark Knight** (500 XP) - Gotham's Guardian
5. **Batman** (1000 XP) - The Caped Crusader
6. **Legend of Gotham** (2000 XP) - Beyond the Mask
7. **The World's Greatest Detective** (3500 XP) - Master of All
8. **Batman Beyond** (5000 XP) - The Future

### XP Rewards
- 10 XP per habit completion
- 5 XP daily bonus per habit
- Streak bonuses: 7d (+25), 14d (+50), 30d (+100), 60d (+200), 100d (+500)

## 🔮 Future Enhancements

- Reward system with Batman-themed unlocks
- Villain battle system
- Gadget collection
- Social features and leaderboards
- More interactive animations

## 📝 License

MIT License - Feel free to use this for your own projects!

## 🤝 Contributing

Contributions are welcome! Feel free to open an issue or submit a pull request.

---

*"It's not who I am underneath, but what I do that defines me."* - Batman

**Made with 🦇 in Gotham City**

