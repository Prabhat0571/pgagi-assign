# ContentHub 📰📚📱

A modern, personalized content dashboard that aggregates news, books, and social media posts in one beautiful interface. Built with Next.js 13, TypeScript, and Redux Toolkit.



## ✨ Features

- **Multi-Source Content Aggregation**: Seamlessly combines news articles, books, and social media posts
- **Real-Time Search**: Search across all content types with instant results
- **Drag & Drop Interface**: Reorder content with intuitive drag-and-drop functionality
- **Favorites System**: Save and manage your favorite content with localStorage persistence
- **Theme Toggle**: Switch between dark and light modes
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Infinite Scroll**: Smooth pagination with automatic content loading
- **Advanced Filtering**: Filter content by type, date, and relevance
- **Settings Panel**: Customize your dashboard experience
- **Trending Content**: Discover popular and trending items

## 🛠️ Tech Stack

- **Framework**: Next.js 13.5.1 with App Router
- **Language**: TypeScript
- **State Management**: Redux Toolkit with RTK Query
- **Styling**: Tailwind CSS
- **Animations**: Framer Motion
- **UI Components**: Radix UI
- **Icons**: Lucide React
- **Drag & Drop**: React Beautiful DnD
- **Theme Management**: next-themes

## 🚀 Getting Started

### Prerequisites

- Node.js 18.x or higher
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/contenthub.git
   cd contenthub
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   ```

3. **Set up environment variables**
   Create a `.env.local` file in the root directory:
   ```env
   NEXT_PUBLIC_GUARDIAN_API_KEY=your_guardian_api_key_here
   ```

4. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📡 API Integration

ContentHub integrates with multiple APIs to provide diverse content:

### News API
- **Guardian News API**: Real-time news articles with comprehensive metadata
- Requires API key registration at [The Guardian Open Platform](https://open-platform.theguardian.com/)

### Books API
- **Open Library API**: Extensive book database with search capabilities
- No API key required

### Social Media
- **JSONPlaceholder**: Mock social media posts for demonstration
- No API key required

## 🏗️ Architecture

### State Management
```
store/
├── api/
│   └── contentApi.ts      # RTK Query API definitions
├── slices/
│   ├── contentSlice.ts    # Content state management
│   ├── preferencesSlice.ts # User preferences
│   └── themeSlice.ts      # Theme state
├── hooks.ts               # Typed Redux hooks
└── store.ts              # Store configuration
```

### Components Structure
```
components/
├── ContentCard/           # Content display cards
│   ├── BookCard.tsx
│   ├── NewsCard.tsx
│   └── SocialCard.tsx
├── ContentGrid/           # Grid layout component
├── Favorites/             # Favorites management
├── Layout/                # App layout components
└── ...                    # Additional UI components
```

## 🎨 UI/UX Features

- **Modern Design**: Clean, minimalist interface with smooth animations
- **Accessibility**: Full keyboard navigation and screen reader support
- **Performance**: Optimized with lazy loading and efficient state management
- **Mobile-First**: Responsive design that works on all devices
- **Dark Mode**: System-aware theme switching

## 📱 Available Scripts

```bash
# Development
npm run dev          # Start development server

# Production
npm run build        # Build for production
npm run start        # Start production server

# Code Quality
npm run lint         # Run ESLint
```

## 🔧 Configuration

### Tailwind CSS
The project uses a custom Tailwind configuration with:
- Custom color palette
- Animation utilities
- Responsive breakpoints
- Dark mode support

### TypeScript
Strict TypeScript configuration for better code quality and developer experience.

## 🚀 Deployment

### Vercel (Recommended)
1. Push your code to GitHub
2. Connect your repository to Vercel
3. Add environment variables in Vercel dashboard
4. Deploy automatically on every push

### Other Platforms
The app can be deployed on any platform that supports Next.js:
- Netlify
- Railway
- DigitalOcean App Platform
- AWS Amplify

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [The Guardian](https://www.theguardian.com/) for their excellent news API
- [Open Library](https://openlibrary.org/) for the comprehensive books database
- [Radix UI](https://www.radix-ui.com/) for accessible UI components
- [Tailwind CSS](https://tailwindcss.com/) for the utility-first CSS framework

