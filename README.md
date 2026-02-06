# Portfolio Website - Gowtham Krishna Karre

A modern, responsive portfolio website showcasing my work in Big Data Analytics, Machine Learning, and Data Engineering.

## 🌟 Features

- **Modern Design**: Dark theme with vibrant gradients and glassmorphism effects
- **Smooth Animations**: Scroll-triggered animations, parallax effects, and micro-interactions
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Interactive Elements**: Hover effects, animated counters, and dynamic navigation
- **SEO Optimized**: Semantic HTML5 and proper meta tags
- **Performance**: Optimized with debounced scroll listeners and efficient DOM manipulation

## 🛠️ Technologies Used

- **HTML5**: Semantic markup for better SEO and accessibility
- **CSS3**: Modern features including:
  - CSS Custom Properties (variables)
  - Flexbox & Grid layouts
  - Glassmorphism effects with backdrop-filter
  - Keyframe animations
  - Responsive design with media queries
- **JavaScript (Vanilla)**: 
  - Intersection Observer API for scroll animations
  - Smooth scrolling
  - Dynamic navigation
  - Form validation
  - Parallax effects

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── styles.css          # Complete styling with animations
├── script.js           # Interactive functionality
└── README.md           # This file
```

## 🚀 How to Run Locally

1. **Clone or download** this repository
2. **Open** `index.html` in your web browser
3. That's it! No build process required.

### Using a Local Server (Recommended)

For the best experience, use a local development server:

**Option 1: Python**
```bash
# Python 3
python -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

**Option 2: Node.js (http-server)**
```bash
npx http-server -p 8000
```

**Option 3: VS Code Live Server**
- Install the "Live Server" extension
- Right-click `index.html` and select "Open with Live Server"

Then open your browser and navigate to `http://localhost:8000`

## 🎨 Customization

### Colors
All colors are defined as CSS variables in `styles.css`. You can easily customize the color scheme by editing the `:root` section:

```css
:root {
    --color-primary: #8b5cf6;
    --color-secondary: #06b6d4;
    --color-accent: #10b981;
    /* ... other variables */
}
```

### Content
Update your information in `index.html`:
- Personal details (name, email, phone, etc.)
- Projects
- Skills
- Education
- Certifications

### Fonts
The website uses Google Fonts (Inter & Outfit). To change fonts, update the `<link>` tag in the HTML and the `--font-body` and `--font-heading` variables in CSS.

## 📱 Responsive Breakpoints

- **Mobile**: < 768px
- **Tablet**: 768px - 1024px
- **Desktop**: > 1024px

## 🌐 Deployment

You can deploy this portfolio website to various platforms:

### GitHub Pages
1. Create a GitHub repository
2. Upload all files
3. Go to Settings > Pages
4. Select your branch and save
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Netlify
1. Create a Netlify account
2. Drag and drop the project folder to Netlify
3. Your site will be deployed instantly

### Vercel
1. Create a Vercel account
2. Import the GitHub repository or upload the folder
3. Deploy with one click

## 📧 Contact Form

The contact form currently uses client-side validation. To enable actual email sending, you can integrate with:

- **Formspree**: Simple form backend
- **EmailJS**: Client-side email sending
- **Netlify Forms**: If hosted on Netlify
- **Custom Backend**: Create your own API endpoint

## 🎯 Performance Tips

- Images are optimized for web
- CSS and JS are minified for production (you can use tools like `cssnano` and `terser`)
- Lazy loading is used for scroll animations via Intersection Observer
- Debounced scroll listeners prevent performance issues

## 📄 License

This project is open source and available for personal and commercial use.

## 🤝 Contributing

Feel free to fork this project and customize it for your own portfolio!

## 📞 Contact

**Gowtham Krishna Karre**
- Email: k.gowtham1105@gmail.com
- Phone: +91-7207221105
- LinkedIn: [linkedin.com/in/gowtham-krishna-karre](https://linkedin.com/in/gowtham-krishna-karre)
- GitHub: [github.com/Gowtham1105](https://github.com/Gowtham1105)

---

Built with ❤️ and lots of ☕
