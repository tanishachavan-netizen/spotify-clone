# Spoofy - Spotify Clone

A pixel-perfect, fully responsive Spotify-style music web UI clone built with **only HTML5 and CSS3**. No JavaScript, no frameworks, no external dependencies—just pure static files.

## Features

- **Pure HTML5 & CSS3** - No JavaScript or frameworks
- **Fully Responsive** - Works on desktop, tablet, and mobile
- **Custom SVG Icons** - 30+ hand-crafted SVG icons
- **24 Original Cover Art SVGs** - Unique album/playlist artwork with gradients and geometric designs
- **CSS Design System** - CSS variables for colors, spacing, typography
- **14 Complete Pages** - Full navigation with all links functional
- **Dark Theme** - Spotify-inspired dark color scheme
- **Accessibility** - Focus-visible states, aria-labels on all icon buttons
- **Mobile Bottom Navigation** - Visible at screen widths below 700px

## Project Structure

```
spotify-clone/
├── assets/
│   ├── icons/                # SVG icons (30 files)
│   │   ├── home.svg / home-filled.svg
│   │   ├── search.svg
│   │   ├── library.svg
│   │   ├── play.svg / pause.svg
│   │   ├── next.svg / prev.svg
│   │   ├── shuffle.svg / repeat.svg
│   │   ├── heart.svg / heart-filled.svg
│   │   ├── settings.svg / user.svg
│   │   ├── volume.svg / volume-mute.svg
│   │   ├── devices.svg / plus.svg / more.svg
│   │   ├── clock.svg / back.svg / forward.svg
│   │   ├── download.svg / verified.svg
│   │   ├── music-note.svg / mic.svg / queue.svg
│   │   ├── podcast.svg / artist.svg / album.svg
│   │   └── ...
│   └── images/
│       ├── avatar.svg         # User profile avatar
│       └── covers/            # 24 original cover art SVGs
│           ├── cover-01.svg through cover-24.svg
├── css/
│   └── styles.css             # Main stylesheet (~3300 lines)
├── index.html                 # Home / Browse page
├── search.html                # Search page with categories
├── library.html               # Your Library page
├── playlist.html              # Playlist detail page
├── album.html                 # Album detail page
├── artist.html                # Artist page
├── liked.html                 # Liked Songs page
├── now-playing.html           # Full-screen player view
├── queue.html                 # Queue / Up Next page
├── collection.html            # "Show All" grid page
├── settings.html              # Settings page
├── login.html                 # Login page
├── signup.html                # Sign up page
├── 404.html                   # Error page
└── README.md                  # This file
```

## Pages Overview

| Page | Description |
|------|-------------|
| `index.html` | Home page with greeting, quick tiles, recently played, recommendations |
| `search.html` | Search page with browse categories grid |
| `library.html` | Your Library with tabs (Playlists, Artists, Albums, Podcasts) |
| `playlist.html` | Playlist detail with header, track table |
| `album.html` | Album detail with simplified track table |
| `artist.html` | Artist page with popular tracks, discography, related artists |
| `liked.html` | Liked Songs collection page |
| `now-playing.html` | Full-screen player with lyrics preview |
| `queue.html` | Queue / Up Next page with now playing and upcoming tracks |
| `collection.html` | "Show All" grid page for expanded sections |
| `settings.html` | Settings with account, playback, privacy, notifications sections |
| `login.html` | Login page with social auth buttons |
| `signup.html` | Sign up page with registration form |
| `404.html` | Error page with helpful links |

## Link Map

Every clickable UI element navigates to a meaningful destination. All pages are reachable within 3 clicks from the home page.

```
index.html (Home)
├── Sidebar Navigation
│   ├── Home → index.html
│   ├── Search → search.html
│   ├── Your Library → library.html
│   ├── Create Playlist → playlist.html
│   └── Liked Songs → liked.html
├── Top Bar
│   ├── User Avatar → settings.html
│   └── Upgrade → 404.html
├── Quick Tiles → playlist.html, album.html, artist.html, liked.html
├── Card Grids
│   ├── Cards → playlist.html, album.html, artist.html
│   └── "Show All" → collection.html
├── Player Bar
│   ├── Cover Art → now-playing.html
│   ├── Play Button → now-playing.html
│   ├── Queue Icon → queue.html
│   ├── Lyrics Icon → now-playing.html
│   ├── Track Title → album.html
│   └── Artist Name → artist.html
└── Mobile Bottom Nav (< 700px)
    ├── Home → index.html
    ├── Search → search.html
    ├── Library → library.html
    └── Liked → liked.html

now-playing.html (Full Player)
├── Back Button → index.html
├── Playing From → playlist.html
├── Artist Link → artist.html
├── Album Link → album.html
└── Action Buttons → queue.html

queue.html (Queue)
├── Track Rows → now-playing.html
├── Sidebar → (standard navigation)
└── Player Bar → (standard navigation)

collection.html (Show All)
├── All Cards → playlist.html, album.html, artist.html
├── Sidebar → (standard navigation)
└── Player Bar → (standard navigation)

404.html (Error)
├── Home Button → index.html
├── Search Button → search.html
└── Helpful Links → all main pages

login.html / signup.html
├── Logo → index.html
├── Social Auth → 404.html
└── Switch Auth → login.html ↔ signup.html
```

## Design System

### Colors

```css
--color-bg-base: #121212       /* Main background */
--color-bg-elevated: #181818   /* Cards, elevated surfaces */
--color-bg-highlight: #282828  /* Hover states */
--color-text-primary: #ffffff  /* Primary text */
--color-text-secondary: #b3b3b3 /* Secondary text */
--color-accent: #1db954        /* Spotify green */
```

### Breakpoints

| Breakpoint | Description |
|------------|-------------|
| `1100px` | Hide right panel |
| `900px` | Collapse sidebar |
| `700px` | Mobile layout with bottom nav |
| `375px` | Small phone adjustments |

### Typography

System font stack for optimal performance:
```css
-apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Oxygen, Ubuntu, Cantarell, 'Fira Sans', 'Droid Sans', 'Helvetica Neue', sans-serif
```

## Getting Started

### Option 1: Open Directly

Simply open `index.html` in your web browser:

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

### Option 2: Use a Local Server

For best results, use a local development server:

```bash
# Python 3
python3 -m http.server 8080

# Python 2
python -m SimpleHTTPServer 8080

# Node.js (with serve)
npx serve

# PHP
php -S localhost:8080
```

Then open `http://localhost:8080` in your browser.

### Option 3: VS Code Live Server

If using VS Code, install the "Live Server" extension and click "Go Live" in the status bar.

## Browser Support

Tested and works in:
- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## Customization

### Changing Colors

Edit the CSS variables in `css/styles.css`:

```css
:root {
  --color-accent: #1db954;  /* Change to your preferred color */
}
```

### Adding New Icons

1. Create an SVG file in `assets/icons/`
2. Use `fill="currentColor"` for color inheritance
3. Reference with `<img src="assets/icons/your-icon.svg" alt="" class="icon">`

### Modifying Layouts

The main layout uses CSS Grid:
```css
.layout {
  display: grid;
  grid-template-columns: 240px 1fr 300px;
  grid-template-rows: 1fr 90px;
}
```

## Notes

- This is a **UI clone only** - there's no actual music playback functionality
- All navigation links work and point to actual pages (no dead ends)
- Cover art uses 24 original SVG images with gradient backgrounds and embedded text
- Forms submit to `index.html` for demonstration purposes
- The player bar is static but visually complete with full navigation
- Mobile bottom navigation appears at screen widths below 700px
- Accessibility features include `:focus-visible` states and `aria-label` on all icon buttons

## Credits

- Design inspired by Spotify's web player interface
- Icons created as custom SVG graphics
- Built as a demonstration of pure HTML/CSS capabilities

## License

This project is for educational and demonstration purposes only. Spotify is a trademark of Spotify AB.