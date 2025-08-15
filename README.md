# Personal Portfolio Website

A clean, modern, and responsive portfolio website built with HTML, CSS, and JavaScript. Perfect for showcasing your skills, projects, and professional experience.

## 🚀 Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean and professional design with smooth animations
- **Interactive Elements**: Hover effects, scroll animations, and smooth transitions
- **Mobile Navigation**: Hamburger menu for mobile devices
- **Contact Form**: Ready-to-use contact form (Formspree integration)
- **SEO Friendly**: Proper meta tags and semantic HTML
- **Fast Loading**: Optimized for performance
- **Cross-browser Compatible**: Works on all modern browsers

## 📁 Project Structure

```
portfolio-website/
├── index.html          # Main HTML file
├── style.css           # CSS styles
├── script.js           # JavaScript functionality
├── README.md           # This file
└── assets/
    └── images/         # Add your images here
        ├── profile.jpg
        ├── project1.jpg
        ├── project2.jpg
        └── project3.jpg
```

## 🛠️ Setup Instructions

### 1. Clone or Download
- Download the project files to your local machine
- Or clone the repository if using Git

### 2. Customize Content
Open `index.html` and update the following:

#### Personal Information
```html
<!-- Update your name -->
<h2 class="logo-heading">Your Name</h2>
<h1 class="my-heading">Your Name</h1>

<!-- Update your role/title -->
<h4 class="sub-heading">Software Developer & Web Designer</h4>

<!-- Update your description -->
<p class="hero-description">
    Your personal description here...
</p>
```

#### Social Links
```html
<!-- Update your social media links -->
<a href="https://github.com/yourusername" class="social-link">
    <i class="fab fa-github"></i>
</a>
<a href="https://linkedin.com/in/yourusername" class="social-link">
    <i class="fab fa-linkedin"></i>
</a>
```

#### About Section
```html
<!-- Update your about text -->
<p>
    Your personal story and background...
</p>
```

#### Skills
```html
<!-- Add or remove skills as needed -->
<div class="skill-card" data-tooltip="Your Skill">
    <i class="fab fa-your-icon"></i>
    <span>Your Skill</span>
</div>
```

#### Projects
```html
<!-- Update project information -->
<div class="project-card">
    <div class="project-image">
        <img src="assets/images/your-project.jpg" alt="Your Project">
    </div>
    <div class="project-content">
        <h3 class="project-title">Your Project Title</h3>
        <p class="project-description">Your project description...</p>
        <div class="project-tech">
            <span class="tech-tag">Technology</span>
        </div>
        <div class="project-links">
            <a href="your-demo-link" class="project-link">
                <i class="fas fa-external-link-alt"></i> Live Demo
            </a>
            <a href="your-github-link" class="project-link">
                <i class="fab fa-github"></i> GitHub
            </a>
        </div>
    </div>
</div>
```

#### Education
```html
<!-- Update your education details -->
<h3>Your Degree</h3>
<p class="institution">Your University</p>
<p class="year">2020 - 2024</p>
```

#### Contact Information
```html
<!-- Update your contact details -->
<p>your.email@example.com</p>
<p>+1 (555) 123-4567</p>
<p>Your City, Country</p>
```

### 3. Add Your Images

1. Add your profile picture as `assets/images/profile.jpg`
2. Add project screenshots as `assets/images/project1.jpg`, `project2.jpg`, etc.
3. Make sure images are optimized for web (recommended size: 800x600px for projects)

### 4. Customize Colors (Optional)

Open `style.css` and update the color scheme:

```css
/* Primary color */
--primary-color: #3498db;

/* Secondary color */
--secondary-color: #2c3e50;

/* Background colors */
--bg-light: #f8f9fa;
--bg-white: #ffffff;
```

## 📧 Contact Form Setup

### Option 1: Formspree (Recommended)
1. Go to [Formspree.io](https://formspree.io)
2. Create a free account
3. Create a new form
4. Copy your form endpoint
5. Update the form action in `index.html`:

```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

### Option 2: Netlify Forms
If deploying to Netlify, add `netlify` attribute:

```html
<form action="/" method="POST" data-netlify="true">
```

### Option 3: EmailJS
For more advanced form handling, consider using EmailJS.

## 🚀 Deployment Options

### GitHub Pages (Free)
1. Create a new repository on GitHub
2. Upload your files
3. Go to Settings > Pages
4. Select source branch (usually `main`)
5. Your site will be available at `https://username.github.io/repository-name`

### Netlify (Free)
1. Go to [Netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Your site will be deployed instantly
4. Get a custom domain or use the provided URL

### Vercel (Free)
1. Go to [Vercel.com](https://vercel.com)
2. Connect your GitHub repository
3. Deploy automatically on every push

### Traditional Hosting
Upload files to any web hosting service via FTP.

## 🎨 Customization Tips

### Adding New Sections
1. Add HTML structure in `index.html`
2. Add corresponding CSS in `style.css`
3. Add JavaScript functionality if needed

### Changing Fonts
1. Import your preferred font from Google Fonts
2. Update the `font-family` in CSS

### Adding Animations
1. Use CSS animations or JavaScript
2. Add classes to elements
3. Define animation properties in CSS

### Adding a Blog Section
1. Create a new section in HTML
2. Style it in CSS
3. Consider using a static site generator for larger blogs

## 📱 Mobile Optimization

The website is already mobile-responsive, but you can:

1. Test on different devices
2. Adjust breakpoints in CSS if needed
3. Optimize images for mobile
4. Test touch interactions

## 🔧 Performance Optimization

1. **Optimize Images**: Compress images using tools like TinyPNG
2. **Minify CSS/JS**: Use online minifiers for production
3. **Use CDN**: Font Awesome is already loaded via CDN
4. **Lazy Loading**: Consider adding lazy loading for images

## 🐛 Troubleshooting

### Common Issues

1. **Images not loading**: Check file paths and ensure images exist
2. **Form not working**: Verify Formspree setup or check console for errors
3. **Mobile menu not working**: Check JavaScript console for errors
4. **Styling issues**: Clear browser cache and check CSS syntax

### Browser Compatibility
- Chrome (recommended)
- Firefox
- Safari
- Edge

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

Feel free to fork this project and customize it for your needs. If you have improvements, consider sharing them with the community.

## 📞 Support

If you need help customizing your portfolio:

1. Check the code comments for guidance
2. Review the HTML structure
3. Modify CSS variables for easy customization
4. Test changes in different browsers

## 🎯 Next Steps

After setting up your portfolio:

1. **Add Real Projects**: Replace placeholder projects with your actual work
2. **Optimize SEO**: Add meta descriptions and keywords
3. **Add Analytics**: Integrate Google Analytics
4. **Regular Updates**: Keep your portfolio current with new projects
5. **Backup**: Keep a backup of your portfolio files

---

**Happy coding! 🚀**

Your portfolio is now ready to showcase your skills and projects to the world! 