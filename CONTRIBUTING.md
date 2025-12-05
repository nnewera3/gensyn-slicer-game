# Contributing to Gensyn Slicer

We welcome contributions to Gensyn Slicer! This document provides guidelines for contributing to the project.

## Development Setup

1. **Fork the repository**
   ```bash
   git clone https://github.com/your-username/gensyn-slicer.git
   cd gensyn-slicer
   ```

2. **Install dependencies**
   ```bash
   pnpm install
   ```

3. **Start development server**
   ```bash
   pnpm dev
   ```

## Project Structure

```
src/
├── components/          # React components
│   ├── GensynSlicer.tsx    # Main game component
│   ├── GensynGameMenu.tsx  # Game menu
│   └── GensynGameOver.tsx  # Game over screen
├── game/               # Game engine
│   ├── Game.ts            # Core game loop
│   ├── Target.ts          # Target objects (slicing targets)
│   ├── Slicer.ts          # Slicing mechanics
│   ├── ParticleSystem.ts  # Particle effects
│   └── SoundManager.ts    # Audio management
└── styles/
    ├── App.css            # Global styles
    ├── index.css          # Base styles
    └── pixel-styles.css   # Gensyn-specific retro styles
```

## Development Guidelines

### Code Style
- Use TypeScript for all new code
- Follow the existing ESLint configuration
- Use meaningful variable and function names
- Add comments for complex logic

### Game Development
- **Target Objects**: Modified in `src/game/Target.ts`
- **Particle Effects**: Modified in `src/game/ParticleSystem.ts`
- **Game Logic**: Modified in `src/game/Game.ts`
- **UI Components**: Modified in `src/components/`

### Gensyn Branding
- **Colors**: Update `tailwind.config.js` and CSS variables
- **Logo**: Replace `public/gensyn-logo.svg`
- **Typography**: Modify `src/pixel-styles.css`

### Testing
- Test gameplay mechanics thoroughly
- Ensure mobile responsiveness
- Check for performance issues
- Verify audio functionality

## Pull Request Process

1. **Create a feature branch**
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. **Make your changes**
   - Follow the existing code style
   - Test thoroughly on different screen sizes
   - Update documentation if needed

3. **Commit with clear messages**
   ```bash
   git commit -m "feat: add new particle effect for slice action"
   ```

4. **Push and create PR**
   ```bash
   git push origin feature/your-feature-name
   ```

## Bug Reports

When reporting bugs, please include:
- Browser and version
- Steps to reproduce
- Expected behavior
- Actual behavior
- Screenshots if applicable

## Feature Requests

We welcome new features that align with the Gensyn brand and improve the gameplay experience:
- Maintain the retro-futuristic aesthetic
- Consider mobile performance
- Keep the core slicing mechanics
- Follow the Gensyn color palette

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

**Happy coding!** 🎮