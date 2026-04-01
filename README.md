# 🎭 Lakorn Vidva 2026

> An interactive Thai drama (Lakorn) web game where players craft their own scenes by dragging and dropping characters, settings, and objects into a storybook — then watch the drama unfold!

## ✨ Features

- **🎬 Interactive Scene Builder** — Drag & drop characters, objects, and settings into scene slots using a beautiful book-style interface
- **📖 Multiple Levels & Outcomes** — Each level presents a unique scenario with branching outcomes based on your choices
- **🎭 Character Selection** — Choose from a cast of characters before diving into the story
- **🖼️ Animated Scenes** — Scenes come alive with sprite animations, flipping, and scaling via Framer Motion
- **📸 GIF Export & Summary** — After completing a level, view your story summary and export it as a GIF
- **🎟️ Discount Code System** — Unlock discount codes through gameplay
- **📱 PWA Support** — Installable as a Progressive Web App with landscape orientation
- **🔲 Fullscreen Mode** — Immersive fullscreen experience with a dedicated toggle
- **🌐 Landing Page** — Showcase page with hero section, cast grid, story section, and video trailer

## 🛠️ Tech Stack

| Category | Technology |
|---|---|
| **Framework** | [React 19](https://react.dev/) + [TypeScript](https://www.typescriptlang.org/) |
| **Build Tool** | [Vite 7](https://vite.dev/) |
| **Styling** | [Tailwind CSS v4](https://tailwindcss.com/) |
| **Animation** | [Framer Motion](https://motion.dev/) |
| **State Management** | [Zustand](https://zustand.docs.pmnd.rs/) |
| **Routing** | [React Router v7](https://reactrouter.com/) |
| **Drag & Drop** | [@dnd-kit](https://dndkit.com/) |
| **GIF Generation** | [gif.js](https://jnordberg.github.io/gif.js/) + [html2canvas](https://html2canvas.hertzen.com/) |
| **Icons** | [Lucide React](https://lucide.dev/) |
| **Deployment** | [Vercel](https://vercel.com/) |
| **Analytics** | [Vercel Analytics](https://vercel.com/analytics) |

## 📁 Project Structure

```
web-lakorn-2026/
├── public/
│   ├── assets/
│   │   ├── backgrounds/      # Scene background images
│   │   ├── characters/       # Character sprite sheets
│   │   ├── fonts/            # Custom fonts
│   │   └── images/           # UI & miscellaneous images
│   ├── manifest.json         # PWA manifest
│   └── gif.worker.js         # Web Worker for GIF encoding
├── src/
│   ├── components/
│   │   ├── Landing/          # Landing page sections
│   │   │   ├── HeroSection.tsx
│   │   │   ├── CastGrid.tsx
│   │   │   ├── CastModal.tsx
│   │   │   ├── StorySection.tsx
│   │   │   ├── VideoSection.tsx
│   │   │   ├── Navbar.tsx
│   │   │   └── Footer.tsx
│   │   ├── Game/             # Core game components
│   │   │   ├── Book.tsx          # Storybook page-flip UI
│   │   │   ├── Scene.tsx         # Scene renderer
│   │   │   ├── DraggableItem.tsx # Draggable item wrapper
│   │   │   ├── Slot.tsx          # Drop target slot
│   │   │   └── Tray.tsx          # Item tray panel
│   │   ├── UI/
│   │   │   └── SettingsModal.tsx
│   │   ├── CharacterSelectionPage.tsx
│   │   ├── LevelSelect.tsx
│   │   ├── GamePage.tsx
│   │   ├── LobbyPage.tsx
│   │   ├── Summary.tsx
│   │   ├── MiniScene.tsx
│   │   ├── EndingCard.tsx
│   │   ├── TicketModal.tsx
│   │   ├── DiscountCodeModal.tsx
│   │   ├── OrientationGuard.tsx
│   │   └── RouteGuard.tsx
│   ├── data/
│   │   └── levels.ts         # Level definitions & scene data
│   ├── store/
│   │   ├── gameStore.ts      # Main game state (Zustand)
│   │   └── settingsStore.ts  # User settings state
│   ├── hooks/
│   │   └── useFullscreen.ts  # Fullscreen API hook
│   ├── types.ts              # TypeScript type definitions
│   ├── App.tsx               # Root router
│   ├── main.tsx              # Entry point
│   └── index.css             # Global styles
├── vercel.json               # Vercel SPA rewrite config
├── vite.config.ts
├── tsconfig.json
└── package.json
```

## 🚀 Getting Started

### Prerequisites

- **Node.js** ≥ 18
- **npm** ≥ 9

### Installation

```bash
# Clone the repository
git clone https://github.com/<your-username>/LakornVidva2026.git
cd LakornVidva2026

# Install dependencies
npm install
```

### Development

```bash
# Start the development server
npm run dev
```

The app will be available at `http://localhost:5173`.

### Build

```bash
# Type-check and build for production
npm run build

# Preview the production build
npm run preview
```

### Lint

```bash
npm run lint
```

## 🎮 How to Play

1. **Landing Page** — Explore the cast, story, and trailer
2. **Start the Game** — Navigate to the game and select your character
3. **Choose a Level** — Pick a scenario from the level selection screen
4. **Build Your Scene** — Drag characters, objects, and settings from the tray into scene slots on the storybook
5. **Watch the Outcome** — See the drama unfold based on your item combinations
6. **View Summary** — Review your story and export it as a GIF to share!

## 🌐 Deployment

This project is configured for **Vercel** deployment with SPA rewrites. Simply connect the repository to Vercel and it will auto-deploy on push.

The `vercel.json` includes a catch-all rewrite rule to support client-side routing.

## 📄 License

This project is private and not licensed for public use.
