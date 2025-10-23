# iPhone Website

Modern and interactive iPhone 15 Pro showcase website. Built with React, Three.js and GSAP, featuring Apple's design language in a professional frontend application.

![iPhone Website Screenshot](public/assets/images/screen.png)

**Live Demo**: [https://murat-kazma-iphone-website.vercel.app/](https://murat-kazma-iphone-website.vercel.app/)

## Features

1. **3D iPhone Models**: Realistic iPhone 15 Pro models with Three.js
2. **Interactive 3D Viewing**: Interactive model rotation with React Three Fiber
3. **Smooth Animations**: Fluid transitions and scroll animations with GSAP
4. **Responsive Video**: Optimized video content for mobile and desktop
5. **Color Options**: Live viewing of different iPhone colors
6. **Size Toggle**: Small and large model views
7. **Modern UI/UX**: Minimalist interface following Apple's design principles
8. **Performance Optimized**: Fast build and development with Vite

## Technologies

1. **Frontend Framework**: React 18
2. **Build Tool**: Vite
3. **3D Graphics**: Three.js, React Three Fiber, React Three Drei
4. **Animations**: GSAP, GSAP React
5. **Styling**: Tailwind CSS
6. **Error Tracking**: Sentry
7. **Deployment**: Vercel

## Requirements

1. Node.js (v14 or higher)
2. npm or yarn
3. Modern web browser (WebGL support)

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/muratkazma0/iphone-website.git
cd iphone-website
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Start Development Server

```bash
npm run dev
```

The application will run at `http://localhost:5173`.

## Available Scripts

```bash
# Start development server
npm run dev

# Create production build
npm run build

# Preview build
npm run preview

# Run linting
npm run lint
```

## Project Structure

```
iphone-website/
├── public/
│   ├── assets/
│   │   ├── images/          # iPhone images and icons
│   │   └── videos/          # Hero and highlight videos
│   └── models/              # 3D iPhone model files (.glb)
├── src/
│   ├── components/          # React components
│   │   ├── Hero.jsx         # Main hero section
│   │   ├── Model.jsx        # 3D iPhone model
│   │   ├── ModelView.jsx    # Model viewing
│   │   ├── Features.jsx     # Feature cards
│   │   ├── Highlights.jsx   # Product highlights
│   │   ├── Navbar.jsx       # Navigation
│   │   └── Footer.jsx       # Footer
│   ├── constants/           # Constants (colors, sizes)
│   ├── utils/              # Helper functions and animations
│   ├── App.jsx             # Main application
│   └── main.jsx            # Entry point
├── package.json
├── vite.config.js          # Vite configuration
├── tailwind.config.js      # Tailwind CSS configuration
└── README.md
```

## Components

- **Hero**: iPhone 15 Pro main showcase section (video + CTA)
- **Model**: Interactive 3D iPhone model (color/size selection)
- **ModelView**: 3D model viewing and rotation
- **Features**: iPhone feature cards
- **Highlights**: Product highlights and videos
- **Navbar**: Navigation menu
- **Footer**: Footer information and links

## Development

### Adding New Components

1. Create new React component in `src/components/` directory
2. Add necessary animations to `src/utils/animations.js` file
3. Style with Tailwind CSS
4. Import into `App.jsx` file

### Adding 3D Models

1. Add `.glb` model file to `public/models/` directory
2. Update `Model.jsx` and `ModelView.jsx` components
3. Define model information in `constants/index.js` file
4. Add required textures to `public/assets/images/` directory

### Adding Animations

1. Create new animation function in `src/utils/animations.js` file
2. Add smooth transitions using GSAP timeline
3. Connect animation to component using `useGSAP` hook

## Build and Deploy

### Production Build

```bash
npm run build
```

Build files will be created in the `dist/` directory.

### Deploy

You can deploy the built files to any static hosting service (Vercel, Netlify, GitHub Pages).

## Contributing

1. Fork this project
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License. See the `LICENSE` file for details.

## Contact

- GitHub: [@muratkazma0](https://github.com/muratkazma0)
- Project Link: [https://github.com/muratkazma0/iphone-website](https://github.com/muratkazma0/iphone-website)

## Acknowledgments

- [Three.js](https://threejs.org/) - 3D graphics library
- [React Three Fiber](https://github.com/pmndrs/react-three-fiber) - React Three.js integration
- [GSAP](https://greensock.com/gsap/) - Animation library
- [Tailwind CSS](https://tailwindcss.com/) - CSS framework

---

⭐ If you liked this project, don't forget to give it a star!
