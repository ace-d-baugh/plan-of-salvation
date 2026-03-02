# Plan of Salvation Interactive Website

An interactive, scroll-based educational website that visualizes The Church of Jesus Christ of Latter-day Saints' doctrine of the Plan of Salvation through engaging side-scrolling mechanics and a semi-3D character journey.

## 🌟 Overview

This project brings the Plan of Salvation to life through modern web technology, guiding users through pre-mortal, mortal, and post-mortal existence. Users scroll horizontally to progress a character through nine key doctrinal waypoints, each with interactive scripture references and educational content.

## ✨ Key Features

### MVP (Phase 1)
- **Horizontal Scroll Navigation**: Smooth side-scrolling through the Plan of Salvation
- **9 Interactive Waypoints**: Key stages from pre-mortal life to kingdoms of glory
- **Semi-3D Character**: Animated character that walks through the plan
- **Interactive Scripture Study**: Clickable scripture references with expandable verses
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Parallax Backgrounds**: Visual depth with themed environments for each phase

### Phase 2 Enhancements
- Audio narration option
- Multiple language support (Spanish, Portuguese, French)
- Printable PDF summary
- Social sharing functionality
- Bookmark specific waypoints
- Enhanced character customization

### Phase 3 Future Features
- Additional teaching plans and discussions
- Study guides and discussion questions
- Gospel Library app integration
- Offline PWA capability
- Usage analytics for missionaries

## 🎯 Target Audience

- **Primary**: Missionaries teaching the fourth discussion
- **Secondary**: Investigators learning about Church doctrine
- **Tertiary**: Church members seeking deeper understanding

## 📖 The Nine Waypoints

### Pre-Mortal Existence
1. **Pre-Mortal Life** - Life with Heavenly Father before birth
2. **The Council in Heaven** - Presentation of the Plan

### Mortal Existence
3. **Birth/Veil** - Entering mortality
4. **Mortal Life** - Time to learn, grow, and choose
5. **Physical Death** - Separation of body and spirit

### Post-Mortal Existence
6. **Spirit World** - Paradise and Spirit Prison
7. **Resurrection** - Reuniting of body and spirit
8. **Judgment** - Standing before God
9. **Kingdoms of Glory** - Celestial, Terrestrial, Telestial kingdoms

**Central Theme**: The Atonement of Jesus Christ (present throughout all waypoints)

## 🛠️ Technology Stack

- **Frontend Framework**: React or Vue.js
- **Scroll Library**: GSAP ScrollTrigger or Locomotive Scroll
- **Animation**: GSAP, Framer Motion, or CSS animations
- **3D Effects**: Three.js (lightweight) or CSS 3D transforms
- **Styling**: Tailwind CSS or styled-components
- **Performance**: Lazy loading, optimized assets, <3s load time

## 🚀 Getting Started

### Prerequisites
- Node.js (v16 or higher)
- npm or yarn
- Modern web browser

### Installation

```bash
# Clone the repository
git clone https://github.com/your-org/plan-of-salvation-interactive.git

# Navigate to project directory
cd plan-of-salvation-interactive

# Install dependencies
npm install

# Start development server
npm run dev
```

### Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build
npm run preview
```

## 📱 Browser Support

- Chrome (latest 2 versions)
- Firefox (latest 2 versions)
- Safari (latest 2 versions)
- Edge (latest 2 versions)
- iOS Safari
- Chrome Mobile

## ♿ Accessibility

This project is committed to WCAG 2.1 AA compliance:
- Full keyboard navigation support
- Screen reader compatible
- High contrast mode support
- Adjustable text sizes
- Alternative navigation for users who cannot scroll smoothly

## 🎨 Design Principles

- **Reverent yet Modern**: Respectful of sacred content with contemporary design
- **Progressive Disclosure**: Information revealed gradually to avoid overwhelming users
- **Accessibility First**: Usable by all ages and technical abilities
- **Scripture-Centered**: Scriptural references anchor each teaching point

## 📊 Success Metrics

### Engagement
- Average time on site
- Completion rate (reaching final waypoint)
- Scripture expansion rate
- Return visitor rate

### Educational Impact
- Waypoints visited per session
- Scripture references clicked
- External resource clicks
- Share rate

## 🗺️ Roadmap

### Q1 2026 (Weeks 1-4)
- ✅ Design mockups and prototypes
- ✅ Doctrinal content finalization

### Q2 2026 (Weeks 5-12)
- 🔄 Core development (scroll, waypoints, character)
- 🔄 Scripture integration and testing

### Q3 2026 (Weeks 13-16)
- ⏳ Beta testing and iteration
- ⏳ Launch preparation and deployment

### Q4 2026+
- ⏳ Phase 2 enhancements
- ⏳ Additional language support
- ⏳ Phase 3 feature development

## 🤝 Contributing

We welcome contributions from the community! Please read our [Contributing Guidelines](CONTRIBUTING.md) before submitting pull requests.

### Development Workflow

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Standards

- Follow ESLint configuration
- Write meaningful commit messages
- Include tests for new features
- Update documentation as needed
- Ensure accessibility compliance

## 🧪 Testing

```bash
# Run unit tests
npm run test

# Run end-to-end tests
npm run test:e2e

# Run accessibility tests
npm run test:a11y

# Generate coverage report
npm run test:coverage
```

## 📄 Documentation

- [Product Requirements Document](PRD.md) - Comprehensive product specifications
- [API Documentation](docs/API.md) - API reference (if applicable)
- [Design System](docs/DESIGN_SYSTEM.md) - UI components and styles
- [Accessibility Guide](docs/ACCESSIBILITY.md) - Accessibility implementation details

## 📜 Scripture Sources

All scripture references are from:
- The Bible (King James Version)
- The Book of Mormon
- Doctrine and Covenants
- Pearl of Great Price

Scripture text is used with permission and properly attributed.

## 🔒 Privacy & Compliance

- No personal data collection in MVP
- COPPA compliant
- Cookie consent (if analytics added)
- See [Privacy Policy](PRIVACY.md) for details

## 📞 Support

For questions, feedback, or technical support:
- 📧 Email: support@planofsalvation.org
- 💬 Issues: [GitHub Issues](https://github.com/your-org/plan-of-salvation-interactive/issues)
- 📖 FAQ: [Frequently Asked Questions](docs/FAQ.md)

## 🙏 Acknowledgments

- The Church of Jesus Christ of Latter-day Saints for doctrinal resources
- Missionary Department for guidance and feedback
- Church Educational System for alignment support
- All beta testers and contributors

## 📋 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌐 Related Resources

- [ChurchofJesusChrist.org](https://www.churchofjesuschrist.org)
- [Gospel Library App](https://www.churchofjesuschrist.org/study/manual/gospel-library)
- [Come, Follow Me](https://www.churchofjesuschrist.org/study/come-follow-me)
- [Preach My Gospel](https://www.churchofjesuschrist.org/study/manual/preach-my-gospel)

## 📈 Project Status

![Build Status](https://img.shields.io/badge/build-passing-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-85%25-green)
![Version](https://img.shields.io/badge/version-1.0.0-blue)
![License](https://img.shields.io/badge/license-MIT-blue)

**Current Phase**: Development (MVP)  
**Target Launch**: Q3 2026  
**Status**: Active Development

---

Made with ❤️ for missionary work and gospel learning
