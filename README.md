# Gensyn Slicer

Interactive arcade slicing game with dynamic object cutting mechanics. Fast, precise and addictive!

![Gensyn Slicer](public/gensyn-logo.svg)

## About

Gensyn Slicer is a fast-paced arcade game where players slice objects by holding the left mouse button and dragging across the screen. The game features pixel-perfect precision, dynamic particle effects, and a sleek retro-futuristic aesthetic inspired by the Gensyn brand.

## Features

- **Fast-paced gameplay**: Slice objects with precision and speed
- **Dynamic particle system**: Realistic physics and visual effects
- **Pixel-perfect precision**: Responsive slicing mechanics
- **Gensyn brand aesthetic**: Retro-futuristic design with pink and cream color palette
- **Sound effects**: Immersive audio feedback
- **Responsive design**: Works on desktop and mobile devices
- **High score tracking**: Challenge yourself to beat your best score

## How to Play

1. **Start the Game**: Click "Start Game" to begin
2. **Slice Objects**: Hold left mouse button and drag across objects to slice them
3. **Stay Sharp**: Don't miss objects - precision is key to scoring high
4. **Beat Your Score**: Try to achieve the highest score possible

## Controls

- **Mouse**: Hold left button and drag to slice
- **Escape**: Pause/Resume game
- **R**: Restart game (when playing or game over)

## Technical Details

Built with modern web technologies:

- **React 18** with TypeScript for robust component architecture
- **Vite** for fast development and optimized builds
- **Tailwind CSS** for utility-first styling with custom Gensyn color palette
- **HTML5 Canvas** for smooth game rendering
- **Custom particle system** for realistic physics effects
- **Web Audio API** for immersive sound design

## Gensyn Branding

The game features a complete Gensyn brand transformation:

- **Color Palette**: Black (#000000), Pale Pink (#FADCD9), Cream (#F2EFE9), Carbon (#1A1A1A), Rose (#CFA6A3)
- **Typography**: Pixel-perfect fonts inspired by retro computing
- **Visual Style**: High-contrast cyber-minimalist aesthetic
- **Logo**: Custom pixelated ring design representing computational nodes

## Development

### Prerequisites

- Node.js 18+ 
- pnpm (recommended) or npm

### Installation

```bash
# Install dependencies
pnpm install

# Start development server
pnpm dev

# Build for production
pnpm build

# Preview production build
pnpm preview
```

### Project Structure

```
src/
├── components/          # React components
│   ├── GensynSlicer.tsx    # Main game component
│   ├── GensynGameMenu.tsx  # Alternative menu component
│   └── GensynGameOver.tsx  # Game over screen
├── game/               # Game logic
│   ├── Game.ts            # Core game loop
│   ├── Slicer.ts          # Slicing mechanics
│   ├── ParticleSystem.ts  # Physics and effects
│   └── SoundManager.ts    # Audio management
├── hooks/              # Custom React hooks
├── lib/                # Utility functions
├── App.tsx             # Main application
├── main.tsx            # Application entry point
├── pixel-styles.css    # Gensyn-specific styles
└── index.css           # Global styles
```

## Browser Support

- Modern browsers with HTML5 Canvas support
- Chrome 88+, Firefox 85+, Safari 14+, Edge 88+

## Credits

- **Game Development**: MiniMax Agent
- **Brand Design**: Inspired by Gensyn visual identity
- **Technology Stack**: React, TypeScript, Vite, Tailwind CSS

## License

This project is created for demonstration purposes and showcases the Gensyn brand transformation of the original Billions Slicer game.

---

**Gensyn Slicer** - Where precision meets digital aesthetics.