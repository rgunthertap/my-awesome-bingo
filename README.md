<div align="center">

# 🎲 Soc Ops

### *Break the ice, one square at a time*

**A modern social Bingo game that turns awkward mixers into engaging connections**

[![Live Demo](https://img.shields.io/badge/demo-live-success?style=for-the-badge&logo=github)](https://rgunthertap.github.io/my-awesome-bingo/)
[![MIT License](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)

[🎮 Play Now](https://rgunthertap.github.io/my-awesome-bingo/) • [📖 Documentation](#getting-started) • [🤝 Contribute](CONTRIBUTING.md)

</div>

---

## ✨ What is Soc Ops?

**Soc Ops** transforms traditional networking into an interactive game experience. Perfect for team events, conferences, workshops, and social gatherings, this digital Bingo card helps people discover shared experiences and spark meaningful conversations.

### 🎯 How It Works

1. **Get Your Card** - Each player receives a unique 5×5 Bingo board filled with different prompts
2. **Mix & Mingle** - Walk around and find people who match the descriptions on your squares
3. **Mark Your Squares** - Tap a square when you find someone who matches
4. **Score BINGO!** - First to get 5 in a row (horizontal, vertical, or diagonal) wins! 🏆

## 🚀 Key Features

<table>
<tr>
<td width="50%">

### 💫 **Beautiful & Responsive**
- Sleek, modern UI built with React 19 and Tailwind CSS 4
- Touch-optimized for mobile devices
- Works seamlessly on phones, tablets, and desktops

</td>
<td width="50%">

### 🎨 **Engaging Gameplay**
- Randomly generated boards for fair play
- Free space in the center for easy starts
- Instant win detection with celebration modal
- Smooth animations and visual feedback

</td>
</tr>
<tr>
<td width="50%">

### 💾 **Smart State Management**
- Game progress auto-saves to localStorage
- Resume your game after closing the browser
- No login or server required

</td>
<td width="50%">

### ⚡ **Lightning Fast**
- Built with Vite for instant hot reload
- Optimized production builds
- Progressive Web App ready

</td>
</tr>
</table>

## 🎪 Perfect For

- 🏢 **Corporate Events** - Team building and ice breakers
- 🎓 **Conferences** - Networking sessions made fun
- 🎉 **Parties** - Social gatherings and meetups
- 👥 **Workshops** - Getting to know your cohort
- 💼 **Onboarding** - Help new team members connect

## 🛠️ Tech Stack

Built with modern, cutting-edge technologies:

- **[React 19](https://react.dev)** - Latest React with enhanced hooks
- **[TypeScript](https://www.typescriptlang.org/)** - Type-safe development
- **[Vite](https://vite.dev)** - Next generation frontend tooling
- **[Tailwind CSS 4](https://tailwindcss.com)** - Utility-first styling with CSS-first configuration
- **[Vitest](https://vitest.dev)** - Lightning fast unit testing
- **GitHub Pages** - Automated deployments

## 🚦 Getting Started

### Prerequisites

- [Node.js 22](https://nodejs.org/) or higher
- npm (comes with Node.js)

### Quick Start

```bash
# Clone the repository
git clone https://github.com/rgunthertap/my-awesome-bingo.git
cd my-awesome-bingo

# Install dependencies
npm install

# Start the development server
npm run dev
```

Visit `http://localhost:5173` in your browser and start playing! 🎮

### Build for Production

```bash
# Create optimized production build
npm run build

# Preview production build locally
npm run preview
```

### Run Tests

```bash
# Run the test suite
npm run test

# Run linting
npm run lint
```

## 📦 Deployment

The project automatically deploys to **GitHub Pages** whenever you push to the `main` branch. The deployment workflow handles:

- ✅ Building the application
- ✅ Running tests and linting
- ✅ Deploying to GitHub Pages
- ✅ Configuring the correct base path

## 🎨 Customization

Want to customize the prompts? Edit the questions in:

```typescript
// src/data/questions.ts
export const questions: string[] = [
  "bikes to work",
  "has lived in another country",
  "has a pet",
  // Add your own creative prompts!
];
```

## 🤝 Contributing

We love contributions! Whether you're fixing bugs, adding features, or improving documentation, your help makes Soc Ops better for everyone.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add some amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Check out our [Contributing Guide](CONTRIBUTING.md) for more details.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🌟 Support

- ⭐ Star this repo if you find it helpful!
- 🐛 [Report bugs](https://github.com/rgunthertap/my-awesome-bingo/issues)
- 💡 [Request features](https://github.com/rgunthertap/my-awesome-bingo/issues)
- 💬 [Ask questions](https://github.com/rgunthertap/my-awesome-bingo/discussions)

## 🙏 Acknowledgments

- Built with ❤️ by [Harald Kirschner](https://github.com/rgunthertap)
- Inspired by the timeless game of Bingo and the power of human connection
- Special thanks to all [contributors](https://github.com/rgunthertap/my-awesome-bingo/graphs/contributors)

---

<div align="center">

**[⬆ back to top](#-soc-ops)**

Made with 🎲 and ☕ | © 2024 Soc Ops

</div>
