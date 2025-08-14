# 🚀 Ankit Mishra - Interactive 3D Data Science Portfolio

<div align="center">
  
  [![Live Demo](https://img.shields.io/badge/Live-Demo-00ff88?style=for-the-badge&logo=vercel)](https://regal-dolphin-32970b.netlify.app/)
  [![GitHub](https://img.shields.io/badge/Source-Code-ff0088?style=for-the-badge&logo=github)](https://github.com/ankit-mishra26/3d-portfolio)
  [![License](https://img.shields.io/badge/License-MIT-0088ff?style=for-the-badge)](LICENSE)
  
  **A cyberpunk-themed 3D interactive portfolio showcasing Data Science & AI/ML expertise**
  
  ![Demo GIF](demo.gif)
  
</div>

---

## 🎯 **About This Project**

An immersive 3D portfolio website built with **Three.js** that transforms traditional portfolio presentation into an interactive cyberpunk experience. Each interactive object represents different aspects of my Data Science journey, featuring real project metrics, technical skills, and professional achievements.

### 🌟 **Why 3D?**
As a Data Scientist passionate about innovation, I believe in pushing boundaries. This portfolio doesn't just show what I've built—it lets you explore it in an engaging, memorable way that reflects my approach to problem-solving and creativity.

---

## ✨ **Features**

### 🎮 **Interactive Experience**
- **4 Interactive 3D Objects**: About, Skills, Projects, Contact
- **Smooth Camera Movement**: Mouse-based navigation with parallax effects
- **Dynamic Lighting System**: Neon lights with realistic shadows
- **Particle Effects**: 100+ floating ambient particles
- **Touch Support**: Full mobile and tablet compatibility

### 🎨 **Visual Effects**
- **Cyberpunk Aesthetic**: Neon green/pink/blue color scheme
- **Real-time Shadows**: Soft shadow mapping for depth
- **Glow Effects**: Interactive objects have dynamic glow
- **Atmospheric Fog**: Distance-based fog for immersion
- **Floating Animations**: Subtle object movement and rotation

### 🎵 **Audio & Extras**
- **Ambient Sound**: Optional Web Audio API background ambience
- **Easter Eggs**: Hidden console commands for developers
- **Loading Screen**: Cyberpunk-themed initialization sequence
- **Responsive Design**: Optimized for all screen sizes

### 🛠️ **Technical Features**
- **Performance Optimized**: 60fps animations with efficient rendering
- **SEO Ready**: Proper meta tags and Open Graph support
- **PWA Ready**: Can be extended to Progressive Web App
- **Accessibility**: Keyboard navigation and screen reader support

---

## 📊 **Portfolio Highlights**

### 🤖 **AI/ML Projects Showcased**
| Project | Tech Stack | Accuracy/Metric | Impact |
|---------|------------|-----------------|--------|
| 🚀 Stock Price Prediction | Python, LSTM, TensorFlow | 76% accuracy, RMSE 1.42 | Smarter trading signals |
| 🎯 Customer Churn Analysis | Python, Random Forest | 85% accuracy, 92% recall | 15% retention increase |
| 💰 Credit Risk Modeling | Python, XGBoost | ROC-AUC 0.91, F1 0.87 | 25% pipeline improvement |
| 🔍 Fake News Detection | Python, LSTM, NLP | 94% accuracy | Reduced misinformed trading |
| 📊 Customer Segmentation | Python, K-means, RFM | 4 key segments | 21% retention boost |
| 🤖 GenAI Financial Assistant | OpenAI, LangChain, RAG | 85% user satisfaction | Real-time financial guidance |

### 🛠️ **Technical Skills Matrix**
- **Languages**: Python, Java, C++, JavaScript, SQL, HTML/CSS
- **AI/ML**: TensorFlow, Scikit-learn, HuggingFace, OpenAI, Pandas, NumPy
- **Web**: React.js, Node.js, Express.js, Three.js, WebGL
- **Cloud**: AWS, Google Cloud Platform, MongoDB, MySQL
- **Visualization**: Power BI, Matplotlib, Seaborn
- **Specialties**: Financial Modeling, Time Series Forecasting, GenAI, RAG Systems

---

## 🚀 **Tech Stack**

### **Frontend**
- **Three.js (r155)** - 3D graphics and WebGL rendering
- **Vanilla JavaScript (ES6+)** - Core functionality and interactions
- **CSS3** - Styling, animations, and responsive design
- **HTML5** - Semantic markup and accessibility

### **Build Tools**
- **Vite** - Fast development server and optimized builds
- **Terser** - JavaScript minification and optimization
- **Legacy Plugin** - Browser compatibility for older devices

### **APIs & Libraries**
- **Web Audio API** - Ambient sound effects
- **Intersection Observer** - Performance-optimized animations
- **RequestAnimationFrame** - Smooth 60fps rendering

---

## 🏃‍♂️ **Quick Start**

### **Prerequisites**
- Node.js (v16 or higher)
- npm or yarn package manager
- Modern browser with WebGL support

### **Installation**

```bash
# Clone the repository
git clone https://github.com/ankit-mishra26/3d-portfolio.git
cd 3d-portfolio

# Install dependencies
npm install

# Start development server
npm run dev
```

### **Development**
```bash
# Development server with hot reload
npm run dev                 # Starts on http://localhost:3000

# Build for production
npm run build              # Creates optimized build in /dist

# Preview production build
npm run preview            # Preview the built files locally
```

### **Deployment**
```bash
# Deploy to Vercel
npm run deploy:vercel

# Deploy to Netlify
npm run deploy:netlify

# Deploy to GitHub Pages
npm run deploy:gh-pages
```

---

## 🎮 **Usage & Navigation**

### **Desktop Controls**
- **Mouse Movement**: Look around the 3D scene
- **Mouse Click**: Interact with glowing objects
- **Scroll**: Zoom in/out (if implemented)
- **ESC Key**: Close any open dialogs

### **Mobile Controls**  
- **Touch & Drag**: Navigate around the scene
- **Tap**: Interact with objects
- **Pinch**: Zoom (if zoom is enabled)

### **Hidden Features** 🎮
Open browser console and try these commands:
```javascript
ankit.help()        // Show all available commands
ankit.stats()       // Display portfolio statistics  
ankit.skills()      // Show technical skill matrix
ankit.projects()    // View project metrics
ankit.contact()     // Get contact information
ankit.matrix()      // Enable matrix rain effect
ankit.mlViz()       // ML neural network visualization
ankit.secret()      // Hidden data explosion effect
```

---

## 📁 **Project Structure**

```
3d-portfolio/
├── 📁 public/                  # Static assets
│   ├── 📄 index.html          # Main HTML file
│   ├── 🖼️ favicon.ico         # Site icon
│   └── 📁 assets/             # Images, models, textures
├── 📁 src/                    # Source code (if modularized)
│   ├── 📁 js/                 # JavaScript modules
│   ├── 📁 css/                # Stylesheets
│   └── 📁 assets/             # Development assets
├── 📄 package.json            # Dependencies and scripts
├── ⚙️ vite.config.js          # Vite configuration
├── 📄 .gitignore             # Git ignore rules
├── 📄 README.md              # This file
└── 🎬 demo.gif               # Portfolio demonstration
```

---

## 🛡️ **Browser Support**

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | 60+ | ✅ Fully Supported |
| Firefox | 55+ | ✅ Fully Supported |
| Safari | 12+ | ✅ Fully Supported |
| Edge | 79+ | ✅ Fully Supported |
| Opera | 47+ | ✅ Fully Supported |
| Mobile Safari | iOS 12+ | ✅ Supported |
| Chrome Mobile | Android 7+ | ✅ Supported |

**WebGL Required**: This portfolio requires WebGL support, available in all modern browsers.

---

## ⚡ **Performance**

### **Optimization Features**
- **Efficient Rendering**: 60fps animations with optimized draw calls
- **Memory Management**: Proper cleanup of geometries and materials  
- **LOD System**: Reduced detail for distant objects (if applicable)
- **Texture Optimization**: Compressed textures for faster loading
- **Code Splitting**: Lazy loading of non-critical assets

### **Performance Metrics**
- **First Contentful Paint**: < 2s
- **Time to Interactive**: < 3s  
- **Bundle Size**: < 500KB (gzipped)
- **Lighthouse Score**: 90+ (Performance)

### **Performance Tips**
- Enable hardware acceleration in browser settings
- Close unnecessary tabs for better GPU performance
- Use latest browser version for optimal WebGL support

---

## 🎨 **Customization Guide**

### **Changing Colors**
```javascript
// In the lighting setup section
const neonLight1 = new THREE.PointLight(0x00ff88, 1, 20); // Green
const neonLight2 = new THREE.PointLight(0xff0088, 0.8, 15); // Pink  
const neonLight3 = new THREE.PointLight(0x0088ff, 0.6, 12); // Blue
```

### **Modifying Content**
1. **About Section**: Update the `about-overlay` div content
2. **Skills**: Modify the skill grid in `skills-overlay`
3. **Projects**: Update project data in `projects-overlay`
4. **Contact**: Change contact information in `contact-overlay`

### **Adding New Objects**
```javascript
// Create new interactive object
const newObjectGeometry = new THREE.BoxGeometry(2, 2, 2);
const newObjectMaterial = new THREE.MeshLambertMaterial({ color: 0x00ffff });
const newObject = new THREE.Mesh(newObjectGeometry, newObjectMaterial);
newObject.userData = { type: 'newSection' };
interactiveObjects.push(newObject);
scene.add(newObject);
```

### **Performance Tuning**
```javascript
// Adjust particle count
const particleCount = 50; // Reduce for better performance

// Lower shadow quality
renderer.shadowMap.enabled = false; // Disable shadows

// Reduce render quality
renderer.setPixelRatio(1); // Force 1x pixel ratio
```

---

## 🚀 **Deployment Options**

### **1. Vercel (Recommended)**
[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/import/project?template=https://github.com/ankit-mishra26/3d-portfolio)

```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

### **2. Netlify**
[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/ankit-mishra26/3d-portfolio)

### **3. GitHub Pages**
```bash
# Enable GitHub Pages in repository settings
npm run deploy:gh-pages
```

### **4. Firebase Hosting**
```bash
firebase init hosting
npm run build  
firebase deploy
```

---

## 🛠️ **Development**

### **Local Development**
```bash
# Start dev server with hot reload
npm run dev

# The server will start on http://localhost:3000
# Changes will automatically reload the browser
```

### **Building for Production**
```bash
# Create optimized production build
npm run build

# Files will be generated in /dist directory
# Upload /dist contents to your hosting provider
```

### **Code Quality**
```bash
# Format code (if Prettier is installed)
npm run format

# Lint code (if ESLint is installed) 
npm run lint
```

---

## 🤝 **Contributing**

Contributions, issues, and feature requests are welcome!

### **How to Contribute**
1. **Fork** the repository
2. **Create** your feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add some AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

### **Development Guidelines**
- Follow existing code style and conventions
- Test thoroughly on multiple browsers and devices
- Update documentation for any new features
- Ensure performance optimization for new additions

---

## 📝 **License**

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

```
MIT License - Feel free to use this project for your own portfolio!
```

---

## 👨‍💻 **About the Developer**

**Ankit Mishra**  
*Data Scientist & AI/ML Engineer*

- 📧 **Email**: ankitmishra.wrk@gmail.com
- 📱 **Phone**: +91 7879761926  
- 🐙 **GitHub**: [github.com/ankit-mishra26](https://github.com/ankit-mishra26)
- 📍 **Location**: Bengaluru, Karnataka, India
- 💼 **Status**: Open to Data Science opportunities

### **Expertise**
- **AI/ML**: TensorFlow, Scikit-learn, Deep Learning, NLP
- **Finance**: Risk Modeling, Time Series, Credit Analysis  
- **Cloud**: AWS, Google Cloud Platform
- **Web**: Full-stack development, Three.js, React

---

## 🙏 **Acknowledgments**

- **Three.js Community** - For the amazing 3D library and documentation
- **Inspiration**: Cyberpunk aesthetics and futuristic UI design  
- **jesse-zhou.com** - Portfolio design inspiration
- **PWSkills** - For the Data Science with GenAI certification program
- **Open Source Community** - For the tools and libraries that made this possible

---

## 📈 **Roadmap**

### **Phase 1** ✅ *Completed*
- [x] Basic 3D scene setup with Three.js
- [x] Interactive object system with raycasting
- [x] Responsive design for mobile and desktop
- [x] Content integration with real project data
- [x] Performance optimization and browser compatibility

### **Phase 2** 🚧 *In Progress*
- [ ] GLTF/GLB 3D model integration
- [ ] Advanced post-processing effects (bloom, SSAO)
- [ ] Contact form with email integration
- [ ] Blog section for technical articles
- [ ] Google Analytics integration

### **Phase 3** 🎯 *Planned*
- [ ] VR/AR support for immersive viewing
- [ ] Real-time data visualization integration
- [ ] Multi-language support (Hindi/English)
- [ ] Dark/Light theme toggle
- [ ] Advanced SEO optimization
- [ ] Performance analytics dashboard

---

## 📊 **Project Stats**

![GitHub repo size](https://img.shields.io/github/repo-size/ankit-mishra26/3d-portfolio)
![GitHub code size](https://img.shields.io/github/languages/code-size/ankit-mishra26/3d-portfolio)  
![GitHub last commit](https://img.shields.io/github/last-commit/ankit-mishra26/3d-portfolio)
![GitHub issues](https://img.shields.io/github/issues/ankit-mishra26/3d-portfolio)

---

## ❤️ **Support**

If this project helped you or inspired your own portfolio:

- ⭐ **Star** this repository
- 🍴 **Fork** it for your own use
- 📤 **Share** it with others
- 🐛 **Report** any bugs or issues
- 💡 **Suggest** new features

---

<div align="center">
  
  **Made with ❤️ and lots of ☕ in Bengaluru**
  
  *Turning data into stories, and stories into experiences*
  
  [![Portfolio](https://img.shields.io/badge/Portfolio-Live-00ff88?style=for-the-badge)](https://regal-dolphin-32970b.netlify.app/)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0077b5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/ankit-mishra-profile)
  [![Email](https://img.shields.io/badge/Email-Contact-ff0088?style=for-the-badge&logo=gmail)](mailto:ankitmishra.wrk@gmail.com)
  
</div>