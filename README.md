# ODERINDE SULIHA BOLANLE - Portfolio Website

A modern, interactive portfolio website showcasing my work as a Backend Software Engineer with immersive 3D animations and glassmorphism design.

## Features

- **3D Animated Background**: Immersive particle system and floating geometric shapes powered by Three.js
- **Glassmorphism Design**: Modern UI with frosted glass effects and smooth transitions
- **Cinematic Loading Screen**: Elegant loading animation with progress indicator
- **Responsive Design**: Fully responsive across all devices and screen sizes
- **Interactive Contact Form**: Integrated with EmailJS for direct messaging
- **Smooth Animations**: Scroll-triggered animations and parallax hover effects
- **Mobile Navigation**: Touch-friendly hamburger menu for mobile devices

## Technologies Used

### Frontend
- HTML5
- CSS3 (Glassmorphism, Animations)
- JavaScript (ES6+)
- Three.js (3D Graphics)

### Libraries & Tools
- [Three.js](https://threejs.org/) - 3D particle system and animations
- [EmailJS](https://www.emailjs.com/) - Contact form integration
- [Font Awesome](https://fontawesome.com/) - Icons
- [Devicon](https://devicon.dev/) - Technology icons
- Google Fonts (Inter, JetBrains Mono)

## Project Structure

```
.
├── index.html          # Main HTML file
├── styles.css          # Stylesheet with glassmorphism effects
├── script.js           # JavaScript for animations and interactions
├── profile.jpg         # Profile image
├── profile-loading.jpg # Loading screen profile image
├── cv.pdf             # Downloadable CV
└── README.md          # Project documentation
```

## Setup & Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/oderindesuliha/portfolio.git
   cd portfolio
   ```

2. **Open in browser**
   - Simply open `index.html` in your web browser
   - Or use a local server for better performance:
   ```bash
   # Using Python
   python -m http.server 8000
   
   # Using Node.js
   npx serve
   ```

3. **Configure EmailJS** (Optional)
   - Sign up at [EmailJS](https://www.emailjs.com/)
   - Update the credentials in `script.js`:
   ```javascript
   const EMAILJS_CONFIG = {
       publicKey: 'YOUR_PUBLIC_KEY',
       serviceId: 'YOUR_SERVICE_ID',
       templateId: 'YOUR_TEMPLATE_ID'
   };
   ```

## Sections

- **Home**: Hero section with introduction and call-to-action buttons
- **About**: Professional background and key information
- **Education**: Academic qualifications and certifications
- **Skills**: Technical skills organized by category
- **Certificates**: Professional certifications
- **Projects**: Featured projects with descriptions and links
- **Contact**: Contact form and social media links

## Key Features Explained

### 3D Background Animation
The portfolio features a sophisticated 3D particle system with:
- 1200+ animated particles in teal color palette
- 15 floating geometric shapes (icosahedrons, octahedrons, tetrahedrons)
- Mouse-responsive camera movement
- Automatic fallback to 2D canvas for unsupported browsers

### Loading Screen
- Animated profile image with pulse effect
- Rotating dashed ring loader
- Percentage-based progress indicator
- Smooth fade-out transition

### Responsive Design
- Desktop: Full-width layout with grid systems
- Tablet: Adjusted columns and spacing
- Mobile: Single-column layout with hamburger menu

## Browser Support

- Chrome (recommended)
- Firefox
- Safari
- Edge
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Optimizations

- Lazy loading for images
- Optimized 3D rendering with requestAnimationFrame
- Reduced motion support for accessibility
- Efficient particle system with boundary wrapping
- Glassmorphism with hardware-accelerated backdrop-filter

## Customization

### Colors
Update CSS variables in `styles.css`:
```css
:root {
    --primary-color: #0d9488;
    --primary-light: #14b8a6;
    --primary-dark: #0f766e;
    --accent-color: #2dd4bf;
}
```

### Content
Edit `index.html` to update:
- Personal information
- Projects
- Skills
- Education
- Contact details

## Contact

- **Email**: oderindesuliha@gmail.com
- **Phone**: +234 813 933 8208
- **Location**: Lagos State, Nigeria
- **GitHub**: [github.com/oderindesuliha](https://github.com/oderindesuliha)
- **LinkedIn**: [linkedin.com/in/oderinde-suliha](https://linkedin.com/in/oderinde-suliha)

## License

© 2026 ODERINDE SULIHA BOLANLE. All rights reserved.

## Acknowledgments

- Three.js community for 3D graphics library
- EmailJS for contact form integration
- Font Awesome and Devicon for icons
- Inspiration from modern glassmorphism design trends
