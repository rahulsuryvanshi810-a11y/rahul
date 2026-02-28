# Rahul - Personal Portfolio Website

A modern, responsive, and interactive portfolio website showcasing projects, skills, and professional experience.

## Features

- **Modern Design**: Sleek dark theme with gradient colors and custom styling
- **Smooth Animations**: Floating cards, fade-in effects, and parallax interactions
- **Fully Responsive**: Works seamlessly on desktop, tablet, and mobile devices
- **Interactive Elements**:
  - Smooth navigation with active section tracking
  - Hover effects on all interactive elements
  - Contact form with validation
  - Parallax mouse effects
  - Scroll animations

## Sections

- **Hero**: Eye-catching introduction with CTA buttons
- **About**: Personal introduction with statistics
- **Projects**: Featured work with technology tags
- **Skills**: Organized by category (Frontend, Backend, Design & Tools)
- **Contact**: Contact form and social media links

## Tech Stack

- **Frontend**: HTML5, CSS3, Vanilla JavaScript
- **Design**: Custom typography, gradients, and animations
- **Styling**: Pure CSS with no frameworks (lightweight and fast)

## File Structure

```
portfolio/
├── index.html      # Main HTML structure
├── styles.css      # All styling and animations
├── script.js       # Interactive functionality
└── README.md       # This file
```

## Getting Started

### Prerequisites
- Any modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3.x (optional, for local server)

### Running Locally

**Option 1: Direct File**
Simply open `index.html` in your web browser.

**Option 2: Local Server (Python)**
```bash
cd portfolio
python -m http.server 8000
```
Then visit `http://localhost:8000` in your browser.

**Option 3: Local Server (Node.js)**
```bash
npm install -g http-server
http-server
```

## Customization

### Update Personal Information
Edit the content in `index.html`:
- Change name, title, and description in the hero section
- Update project details in the projects section
- Modify skills in the skills section
- Add social media links in the contact section

### Customize Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #6366f1;      /* Indigo */
    --secondary-color: #ec4899;    /* Pink */
    --tertiary-color: #06b6d4;     /* Cyan */
    --dark-bg: #0f172a;            /* Dark background */
}
```

### Add Your Projects
Replace the sample projects in the projects section with your actual work. Include:
- Project title
- Description
- Technologies used
- Link to project

## Performance

- **Lightweight**: No external libraries or frameworks
- **Fast Load**: Optimized CSS and minimal JavaScript
- **SEO Friendly**: Proper semantic HTML structure
- **Accessibility**: Semantic markup for better screen reader support

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Deployment

### Deploy to GitHub Pages
1. Push code to GitHub
2. Go to Settings > Pages
3. Select "Deploy from a branch"
4. Choose `main` branch and `/root` folder
5. Your site will be live at `https://yourusername.github.io/portfolio`

### Other Hosting Options
- Netlify (automatic deploys from GitHub)
- Vercel
- AWS S3 + CloudFront
- Firebase Hosting
- NameCheap/GoDaddy hosting

## Future Enhancements

- Dark/Light mode toggle
- Blog section
- Resume download
- Project filter by technology
- Email form integration
- Analytics tracking

## License

This project is open source and available under the MIT License.

## Contact

Feel free to reach out for collaboration or inquiries!

---

Made with by Rahul
