# Sound Engineer Professional Website

A modern, responsive website designed for live sound engineers to showcase their services, portfolio, and equipment.

## 🎵 Features

- **Modern Dark Theme**: Professional audio industry aesthetic with sleek design
- **Fully Responsive**: Works perfectly on desktop, tablet, and mobile devices
- **Smooth Animations**: Engaging scroll animations and hover effects
- **Interactive Navigation**: Fixed navbar with smooth scrolling to sections
- **Portfolio Showcase**: Grid layout for displaying past events and venues
- **Services Section**: Comprehensive list of live sound engineering services
- **Equipment List**: Detailed categorization of professional audio gear
- **Contact Form**: Validated contact form for client inquiries
- **SEO Optimized**: Semantic HTML and meta tags for better search visibility

## 📁 Project Structure

```
sound-engineer-website/
├── index.html          # Main HTML file
├── css/
│   └── styles.css      # All styling and responsive design
├── js/
│   └── script.js       # Interactive functionality
├── images/             # Placeholder for your images
└── README.md           # This file
```

## 🚀 Getting Started

### Option 1: Open Directly in Browser
1. Navigate to the `sound-engineer-website` folder
2. Double-click `index.html` to open in your default browser

### Option 2: Use a Local Server (Recommended)
Using a local server prevents CORS issues and provides a better development experience.

**Using Python:**
```bash
cd sound-engineer-website
python -m http.server 8000
```
Then open `http://localhost:8000` in your browser.

**Using Node.js (with npx):**
```bash
cd sound-engineer-website
npx http-server -p 8000
```

**Using VS Code Live Server Extension:**
1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

## 🎨 Customization Guide

### 1. Personal Information

**Update Contact Details** (in `index.html`):
- Line 295-305: Update email, phone, and location
- Line 308-312: Add your social media links

**Update About Section** (in `index.html`):
- Line 88-90: Replace with your professional bio
- Line 91-98: Update statistics (events, years, satisfaction)

### 2. Brand Identity

**Change Brand Name** (in `index.html`):
- Line 17: Update page title
- Line 23-26: Update navigation brand
- Line 383-386: Update footer brand

**Customize Colors** (in `css/styles.css`):
Edit the CSS variables at the top of the file (lines 10-20):
```css
--primary-color: #00d4ff;    /* Main accent color */
--secondary-color: #ff006e;  /* Secondary accent */
--accent-color: #8338ec;     /* Gradient accent */
```

### 3. Add Your Images

Replace the placeholder elements with real images:

**Profile Photo** (line 82-86 in `index.html`):
```html
<div class="about-image">
    <img src="images/profile.jpg" alt="Your Name">
</div>
```

**Portfolio Images** (lines 177-267 in `index.html`):
```html
<div class="portfolio-image">
    <img src="images/event1.jpg" alt="Event Name">
</div>
```

**Add corresponding CSS** (in `css/styles.css`):
```css
.about-image img,
.portfolio-image img {
    width: 100%;
    height: 100%;
    object-fit: cover;
}
```

### 4. Update Services

Edit the services section (lines 109-174 in `index.html`) to match your specific offerings.

### 5. Update Equipment List

Modify the equipment categories (lines 270-349 in `index.html`) to reflect your actual gear.

### 6. Portfolio Projects

Update portfolio items (lines 177-267 in `index.html`) with your real projects:
- Replace placeholder titles and descriptions
- Add actual event photos
- Update tags to match project types

### 7. Contact Form Integration

The contact form currently simulates submission. To make it functional:

**Option A: Use a Form Service**
- [Formspree](https://formspree.io/)
- [Netlify Forms](https://www.netlify.com/products/forms/)
- [EmailJS](https://www.emailjs.com/)

**Option B: Backend Integration**
Update the form submission code in `js/script.js` (lines 130-165) to connect to your backend API.

## 🌐 Deployment

### Deploy to Netlify (Free)
1. Create account at [netlify.com](https://www.netlify.com/)
2. Drag and drop the `sound-engineer-website` folder
3. Your site is live!

### Deploy to GitHub Pages (Free)
1. Create a GitHub repository
2. Push your code
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at `username.github.io/repository-name`

### Deploy to Vercel (Free)
1. Create account at [vercel.com](https://vercel.com/)
2. Import your GitHub repository
3. Deploy with one click

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🔧 Technical Details

### Technologies Used
- **HTML5**: Semantic markup
- **CSS3**: Modern styling with Flexbox and Grid
- **Vanilla JavaScript**: No dependencies
- **Font Awesome 6.4.0**: Icon library (CDN)

### Performance Features
- Optimized CSS with CSS variables
- Efficient JavaScript with event delegation
- Intersection Observer for scroll animations
- Smooth scrolling with native CSS
- Mobile-first responsive design

## 📝 Customization Tips

1. **Typography**: Change fonts by updating `--font-primary` and `--font-heading` in CSS variables
2. **Spacing**: Adjust spacing scale in CSS variables (`--spacing-xs` through `--spacing-xl`)
3. **Animations**: Modify transition speeds with `--transition-fast`, `--transition-normal`, `--transition-slow`
4. **Layout**: Grid and flexbox layouts are easy to adjust in the CSS

## 🐛 Troubleshooting

**Icons not showing?**
- Check internet connection (Font Awesome loads from CDN)
- Verify the CDN link in `index.html` line 11

**Animations not working?**
- Ensure JavaScript is enabled in browser
- Check browser console for errors

**Form not submitting?**
- Currently simulated - integrate with a backend or form service
- Check `js/script.js` lines 130-165 for integration instructions

## 📄 License

This template is free to use for personal and commercial projects. Attribution is appreciated but not required.

## 🤝 Support

For questions or issues:
1. Check this README thoroughly
2. Review the code comments in HTML, CSS, and JS files
3. Test in different browsers

## 🎯 Next Steps

1. Replace all placeholder content with your information
2. Add your professional photos and event images
3. Customize colors to match your brand
4. Set up contact form with a backend service
5. Test on multiple devices
6. Deploy to your preferred hosting platform
7. Share your new professional website!

---

**Built with ❤️ for sound engineers who want to showcase their craft professionally.**