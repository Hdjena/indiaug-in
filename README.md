# IndiaUG.in - India's #1 Undergraduate College Directory

A production-grade, SEO-optimized, mobile-first website for Indian Class 12 students to discover, filter, compare, and bookmark undergraduate college programs across India.

![IndiaUG](https://img.shields.io/badge/Status-Production Ready-brightgreen)
![NIRF](https://img.shields.io/badge/Data-NIRF 2024-blue)
![Colleges](https://img.shields.io/badge/Colleges-128+-orange)
![Streams](https://img.shields.io/badge/Streams-15-blue)

## Features

- **120+ Colleges** across 15 streams
- **NIRF 2024 Rankings** for accurate college assessment
- **Advanced Filters**: Type, Stream, Degree, State, Exam, Fees, Rank, Placement, Difficulty, Hostel, Scholarships
- **Compare Tool**: Compare up to 3 colleges side-by-side
- **Bookmarks**: Save and export your favorite colleges
- **Dark Mode**: Eye-friendly dark theme
- **Responsive Design**: Works on mobile, tablet, and desktop
- **SEO Optimized**: Structured data, meta tags, semantic HTML
- **Accessibility**: WCAG compliant, keyboard navigable

## Streams Covered

1. 🔧 Engineering
2. 🩺 Medical
3. ⚖️ Law
4. 💼 Management
5. 🔬 Science
6. 📊 Commerce
7. 🏛️ Arts & Humanities
8. 🎨 Design
9. 🌾 Agriculture
10. 🏗️ Architecture
11. 💊 Pharmacy
12. 💻 Computer Applications
13. 🏨 Hotel Management
14. 📚 Education
15. 🖼️ Fine Arts

## Quick Start

### Option 1: Open Directly
Simply open `index.html` in any modern web browser.

```bash
# On macOS
open index.html

# On Linux
xdg-open index.html

# On Windows
start index.html
```

### Option 2: Local Server (Recommended for development)

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

## Deployment

### GitHub Pages (Free)

1. Create a new repository on GitHub
2. Push all files to the repository:
```bash
git init
git add .
git commit -m "Initial commit"
git remote add origin https://github.com/yourusername/indiaug.in.git
git push -u origin main
```
3. Go to Repository Settings → Pages
4. Select "main" branch and "/ (root)" folder
5. Your site will be live at `https://yourusername.github.io/indiaug.in`

### Netlify (Free)

1. Go to [netlify.com](https://netlify.com)
2. Sign up/Login with GitHub
3. Click "Add new site" → "Import an existing project"
4. Connect your GitHub repository
5. Deploy settings:
   - Build command: (leave empty)
   - Publish directory: `/`
6. Click "Deploy site"

Your site will be live at `https://random-name.netlify.app` (custom domain available)

### Vercel (Free)

1. Go to [vercel.com](https://vercel.com)
2. Sign up/Login with GitHub
3. Click "New Project" → Import your repository
4. Framework Preset: "Other"
5. Click "Deploy"

Your site will be live at `https://your-project.vercel.app`

### Cloudflare Pages (Free)

1. Go to [pages.cloudflare.com](https://pages.cloudflare.com)
2. Connect your GitHub repository
3. Set build command: (leave empty)
4. Set output directory: `/`
5. Deploy

### Custom Domain

All platforms support custom domains. After deployment:

1. Add your domain in platform settings
2. Update DNS records as instructed:
   - Add CNAME record: `@` → `your-site.platform.com`
   - Or A record for apex domain

## Project Structure

```
college-finder/
├── index.html      # Main HTML + all JS logic
├── style.css       # Complete design system (CSS variables, animations)
├── data.js         # 128 college entries across 15 streams
├── README.md       # This file
└── .nojekyll       # For GitHub Pages (prevents Jekyll processing)
```

## Data Sources

- **NIRF 2024 Rankings**: Official Ministry of Education data
- **College Websites**: Direct information from official sites
- **Student Reviews**: Aggregated from multiple sources

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- No external dependencies (pure HTML/CSS/JS)
- Optimized for Lighthouse scores 90+
- Lazy loading images (if added)
- Debounced search (250ms)
- CSS animations (GPU accelerated)

## SEO Checklist

- [x] Semantic HTML5 tags
- [x] Meta tags (title, description, keywords)
- [x] Open Graph tags
- [x] Structured data (JSON-LD)
- [x] Canonical URL
- [x] Robots meta
- [x] Viewport meta
- [x] Alt text on images
- [x] Skip to content link

## Accessibility

- [x] Keyboard navigable
- [x] ARIA labels on interactive elements
- [x] Role attributes on panels/modals
- [x] Focus trap in modals
- [x] Skip to content link
- [x] Color contrast 4.5:1+
- [x] Screen reader friendly

## Customization

### Changing Colors
Edit CSS variables in `style.css`:

```css
:root {
  --navy: #0f2244;
  --orange: #f76c1b;
  --cream: #faf9f7;
  /* ... more variables */
}
```

### Adding Colleges
Edit `data.js` and add new entries to the `COLLEGES_DATA` array following the existing format.

### Adding Features
The JavaScript is modular. Key functions:
- `renderColleges()` - Main rendering
- `applyFilters()` - Filter logic
- `openPanel(id)` - Detail panel
- `toggleBookmark(id)` - Bookmark management
- `toggleCompare(id)` - Compare feature

## License

This project is for educational purposes. College data is sourced from public NIRF rankings and official college websites.

## Contributing

Contributions welcome! Please read the contribution guidelines first.

1. Fork the repository
2. Create your feature branch
3. Commit your changes
4. Push to the branch
5. Open a Pull Request

## Support

For issues or feature requests, please open an issue on GitHub.

---

**Made with ❤️ for Indian Students**

© 2025 IndiaUG.in | Not affiliated with NIRF or any educational institution
