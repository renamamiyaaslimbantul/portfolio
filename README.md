# 🚀 Personal Portfolio Template

A clean, modern, and fully customizable portfolio website template. Built with vanilla HTML, CSS, and JavaScript — no frameworks required.

![Portfolio Preview](https://via.placeholder.com/800x400?text=Portfolio+Preview)

## ✨ Features

- **Dark/Light Mode** — Toggle between themes with smooth transitions
- **Responsive Design** — Looks great on all devices
- **Smooth Scrolling** — Seamless navigation experience
- **Scroll Animations** — Subtle fade-in effects as you scroll
- **Mobile-First** — Optimized for mobile devices
- **No Dependencies** — Pure HTML, CSS, and JavaScript
- **Easy to Customize** — Well-organized and commented code

---

## 📁 File Structure

```
portfolio/
├── index.html      # Main HTML file
├── styles.css      # All styles and theme variables
├── script.js       # JavaScript functionality
├── assets/         # Assets for website
└── README.md       # This file
```

---

## 🎨 How to Customize

### 1. Personal Information

Open `index.html` and update the following:

#### Hero Section (Lines ~55-75)
```html
<h1 class="hero-name">Your Name</h1>
<p class="hero-title">Informatics Student | Web Developer</p>
<p class="hero-tagline">I build clean, functional web experiences.</p>
```

#### Profile Image
Replace the placeholder image URL with your own:
```html
<img src="assets/your-image.jpg" alt="Profile" class="profile-img">
```

#### Social Links
Update the GitHub and LinkedIn URLs:
```html
<a href="https://github.com/YOUR-USERNAME" ...>
<a href="https://linkedin.com/in/YOUR-USERNAME" ...>
```

---

### 2. About Section

Edit the about text (around line ~100):
```html
<div class="about-content animate-on-scroll">
    <p>Your bio goes here. Keep it short and impactful.</p>
    <p>Add another line if needed.</p>
</div>
```

---

### 3. Skills Section

Modify the skill tags in each category:

```html
<div class="skill-category animate-on-scroll">
    <h3>Languages</h3>
    <div class="skill-tags">
        <span class="skill-tag">HTML</span>
        <span class="skill-tag">CSS</span>
        <!-- Add or remove tags as needed -->
    </div>
</div>
```

---

### 4. Projects Section

Each project follows this structure:

```html
<div class="project-card animate-on-scroll">
    <div class="project-image">
        <img src="assets/project-screenshot.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <h3 class="project-title">Project Name</h3>
        <p class="project-description">
            One-sentence description of what the project does.
        </p>
        <div class="project-tech">
            <span>Tech 1</span>
            <span>Tech 2</span>
        </div>
        <div class="project-links">
            <a href="LIVE-DEMO-URL" class="btn btn-small btn-primary">Live Demo</a>
            <a href="GITHUB-URL" class="btn btn-small btn-secondary">GitHub</a>
        </div>
    </div>
</div>
```

**To add more projects:** Copy the entire `<div class="project-card">...</div>` block and paste it below the last project.

---

### 5. Contact Section

Update your email address:
```html
<a href="mailto:your.email@example.com" class="btn btn-primary btn-large">Say Hello</a>
```

---

### 6. Footer

Update the copyright and year:
```html
<p>&copy; <span id="currentYear"></span> Your Name. All rights reserved.</p>
```

The year updates automatically via JavaScript.

---

## 🎨 Customizing Colors

All colors are defined as CSS variables in `styles.css`. Edit the `:root` section to change the color scheme:

```css
:root {
    /* Dark Theme (Default) */
    --bg-primary: #0a0a0a;
    --bg-secondary: #141414;
    --accent: #6366f1;          /* Main accent color */
    --accent-hover: #818cf8;
    --gradient-start: #6366f1;  /* Gradient colors */
    --gradient-end: #8b5cf6;
    /* ... more variables */
}

/* Light Theme */
[data-theme="light"] {
    --bg-primary: #ffffff;
    --bg-secondary: #f8f9fa;
    /* ... more variables */
}
```

### Popular Accent Color Options

| Color | Hex Code |
|-------|----------|
| Indigo (default) | `#6366f1` |
| Emerald | `#10b981` |
| Rose | `#f43f5e` |
| Amber | `#f59e0b` |
| Cyan | `#06b6d4` |
| Violet | `#8b5cf6` |

---

## 🔧 Customizing Fonts

The template uses **Inter** from Google Fonts. To change:

1. Go to [Google Fonts](https://fonts.google.com)
2. Select your font
3. Replace the `<link>` tag in `index.html`:
```html
<link href="https://fonts.googleapis.com/css2?family=YOUR-FONT:wght@400;500;600;700&display=swap" rel="stylesheet">
```
4. Update the font-family in `styles.css`:
```css
--font-family: 'Your Font', sans-serif;
```

---

## 📱 Responsive Breakpoints

The template uses these breakpoints:

| Breakpoint | Target Devices |
|------------|----------------|
| `1024px` | Tablets (landscape) |
| `768px` | Tablets (portrait) |
| `480px` | Mobile phones |

---

## 🚀 Deployment

### GitHub Pages (Free)

1. Create a repository on GitHub
2. Push your files to the repo
3. Go to **Settings** → **Pages**
4. Select **main** branch and **/(root)**
5. Your site will be live at `https://username.github.io/repo-name`

### Netlify (Free)

1. Go to [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Done! Get a free `.netlify.app` domain

### Vercel (Free)

1. Go to [vercel.com](https://vercel.com)
2. Connect your GitHub repo
3. Deploy with one click

---

## 💡 Tips

1. **Optimize Images** — Use [TinyPNG](https://tinypng.com) to compress images
2. **Accessibility** — Keep the `aria-label` attributes on icon buttons
3. **SEO** — Update the `<title>` tag and add meta descriptions
4. **Performance** — Images should be under 200KB each

---

## 🛠️ Optional Enhancements

### Enable Typing Animation

In `script.js`, uncomment and call `initTypingAnimation()`:
```javascript
document.addEventListener('DOMContentLoaded', () => {
    // ... other functions
    initTypingAnimation();
});
```

### Enable Parallax Effect

```javascript
document.addEventListener('DOMContentLoaded', () => {
    // ... other functions
    initParallax();
});
```

### Enable Mouse Follow Effect on Blob

```javascript
document.addEventListener('DOMContentLoaded', () => {
    // ... other functions
    initMouseFollow();
});
```

---

## 🙏 Credits

- Font: [Inter](https://fonts.google.com/specimen/Inter) by Rasmus Andersson
- Icons: Inline SVG icons
- Inspiration: Modern portfolio trends

---

**Happy coding! 🎉**
