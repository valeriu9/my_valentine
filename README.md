# 💕 Valentine's Day Proposal Website

A beautiful, interactive Valentine's Day proposal website with animations, photos, and a fun "Will you be my Valentine?" question.

## ✨ Features

- Floating hearts background animation
- Photo gallery with hover effects
- Embedded YouTube video with autoplay
- Interactive "Yes" and "No" buttons (No button runs away!)
- Celebration animation when "Yes" is clicked
- Fully responsive design
- Beautiful gradient background

## 📁 Project Structure

```
valentine-website/
├── index.html          # Main website file
├── images/             # All images organized here
│   ├── theo.png
│   ├── titi1.jpg
│   ├── titi2.jpg
│   ├── titi3.jpg
│   ├── valentine-card.gif
│   ├── watering.gif
│   └── roses.gif
└── README.md
```

## 🚀 Usage

### Test Locally

Simply open `index.html` in your web browser to view the website.

### Deploy to GitHub Pages

#### Option A: Using GitHub Desktop or Web Interface

1. Create a new repository on GitHub (e.g., `valentine-proposal`)
2. Upload all files from this folder to the repository
3. Go to Settings → Pages
4. Under "Source", select "Deploy from a branch"
5. Select the `main` branch and `/ (root)` folder
6. Click Save
7. Your site will be available at: `https://[your-username].github.io/valentine-proposal/`

#### Option B: Using Git Command Line

```bash
# Initialize git repository
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit - Valentine's proposal website"

# Create main branch
git branch -M main

# Add your GitHub repository as remote
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git

# Push to GitHub
git push -u origin main
```

Then enable GitHub Pages in your repository settings as described in Option A.

## 🎨 Customization

### Change Colors

Edit the CSS variables in `index.html`:
- `background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);` - Main background gradient
- `.proposal-title { color: #ff1744; }` - Title color
- `.btn-yes { background: linear-gradient(135deg, #ff1744 0%, #f50057 100%); }` - Yes button color

### Change Text

- Main header: Search for "A Special Message For You"
- Proposal text: Search for "Will you be my Valentine?"
- Success message: Search for "Yay! You made me the happiest!"

### Change Video

Replace the YouTube video URL in the iframe:
```html
src="https://www.youtube.com/embed/YOUR-VIDEO-ID?autoplay=1&mute=0&loop=1&playlist=YOUR-VIDEO-ID"
```

## 📱 Browser Compatibility

Works on all modern browsers:
- Chrome/Edge
- Firefox
- Safari
- Mobile browsers

## ❤️ Special Notes

- The "No" button will move away when you hover over it - making it nearly impossible to click!
- The "Yes" button triggers a beautiful celebration animation
- All animations are smooth and responsive
- The design is mobile-friendly

## 🎉 Have Fun!

Good luck with your Valentine's proposal! 💕

