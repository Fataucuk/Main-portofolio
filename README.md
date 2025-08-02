# Professional Portfolio Website

A modern, responsive portfolio website built with React, Tailwind CSS, and Framer Motion. Features a beautiful black and blue color theme with cool animations and a certificate upload functionality.

## 🚀 Features

- **Modern Design**: Clean, professional design with glass morphism effects
- **Responsive**: Fully responsive across all devices
- **Animations**: Smooth animations using Framer Motion
- **Certificate Upload**: Easy certificate upload and management
- **Interactive Elements**: Hover effects and micro-interactions
- **Dark Theme**: Beautiful dark theme with blue accents
- **Contact Form**: Functional contact form with validation
- **Project Showcase**: Animated project cards with filtering
- **Skills Visualization**: Animated skill bars and progress indicators

## 🛠️ Technologies Used

- **React 18** - Frontend framework
- **Tailwind CSS** - Utility-first CSS framework
- **Framer Motion** - Animation library
- **React Dropzone** - File upload functionality
- **Lucide React** - Icon library
- **React Intersection Observer** - Scroll animations

## 📦 Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd portfolio-website
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   Navigate to `http://localhost:3000`

## 🎨 Customization

### Colors
The color scheme can be customized in `tailwind.config.js`:
```javascript
colors: {
  primary: {
    // Blue color palette
    50: '#eff6ff',
    100: '#dbeafe',
    // ... more shades
  },
  dark: {
    // Dark color palette
    50: '#f8fafc',
    100: '#f1f5f9',
    // ... more shades
  }
}
```

### Content
Update the content in the component files:
- `src/components/Hero.js` - Hero section content
- `src/components/About.js` - About section content
- `src/components/Skills.js` - Skills and proficiency levels
- `src/components/Projects.js` - Project showcase
- `src/components/Contact.js` - Contact information

### Certificate Upload
The certificate upload feature allows users to:
- Drag and drop certificate files
- Add certificate details (name, issuer, date)
- View uploaded certificates in a grid layout
- Download or view certificates
- Remove certificates

## 📱 Sections

1. **Header** - Navigation with smooth scrolling
2. **Hero** - Animated introduction with background effects
3. **About** - Personal information with statistics
4. **Skills** - Animated skill bars and categories
5. **Projects** - Project showcase with filtering
6. **Certificates** - Certificate display with upload functionality
7. **Contact** - Contact form and information
8. **Footer** - Social links and quick navigation

## 🎯 Key Features

### Certificate Upload System
- Drag and drop file upload
- Support for images (JPG, PNG, GIF) and PDFs
- File size validation (max 5MB)
- Certificate details form
- Preview uploaded certificates
- Download and view functionality

### Animations
- Scroll-triggered animations
- Hover effects on cards and buttons
- Background gradient animations
- Loading states and transitions
- Micro-interactions throughout

### Responsive Design
- Mobile-first approach
- Tablet and desktop optimizations
- Flexible grid layouts
- Touch-friendly interactions

## 🚀 Deployment

### Build for Production
```bash
npm run build
```

### Deploy to Netlify
1. Connect your repository to Netlify
2. Set build command: `npm run build`
3. Set publish directory: `build`

### Deploy to Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📞 Support

If you have any questions or need help, feel free to reach out!

---

**Built with ❤️ using React, Tailwind CSS, and Framer Motion** 