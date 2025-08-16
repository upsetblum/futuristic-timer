# 🚀 Futuristic Blog CMS

A modern, Notion-like content management system with a sleek futuristic design. Built for creators who want a beautiful, efficient blogging platform without the complexity.

[![Next.js](https://img.shields.io/badge/Next.js-14-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.0-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

## ✨ Features

### 🎨 Modern Design System
- **Glassmorphism UI** with blur effects and transparency
- **Dark/Light theme** toggle with smooth transitions
- **Futuristic aesthetic** with neon accents and gradients
- **Mobile-first** responsive design
- **Smooth animations** and micro-interactions

### ✍️ Notion-like Editor
- **Block-based editing** system
- **Drag & drop** content reordering
- **Rich text formatting** (bold, italic, code, etc.)
- **Multiple content blocks**: headings, lists, images, code blocks
- **Slash commands** for quick formatting
- **Auto-save** functionality

### 📝 Content Management
- **Draft/Published** workflow
- **Project titles** with prominent typography
- **Tag system** for organization
- **Content search** and filtering
- **Export options** (Markdown, PDF)
- **Real-time preview** mode

### 🔧 Developer Experience
- **TypeScript** for type safety
- **Modern Next.js 14** with App Router
- **Component-based** architecture
- **Custom design system** with CSS variables
- **Performance optimized** with Core Web Vitals focus

## 🖥️ Screenshots

### Dark Theme
![Dark Theme Editor](https://via.placeholder.com/800x500/0a0a0b/00ff88?text=Dark+Theme+Editor)

### Light Theme
![Light Theme Editor](https://via.placeholder.com/800x500/f5f7fa/00cc6a?text=Light+Theme+Editor)

### Mobile View
![Mobile Responsive](https://via.placeholder.com/400x600/141517/0066ff?text=Mobile+View)

## 🚀 Quick Start

### Prerequisites
- Node.js 18+ 
- npm, yarn, or pnpm
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/yourusername/futuristic-blog-cms.git
   cd futuristic-blog-cms
   ```

2. **Install dependencies**
   ```bash
   npm install
   # or
   yarn install
   # or
   pnpm install
   ```

3. **Run the development server**
   ```bash
   npm run dev
   # or
   yarn dev
   # or
   pnpm dev
   ```

4. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

### Environment Setup

Create a `.env.local` file in the root directory:

```env
# Database (optional for MVP)
DATABASE_URL="your-database-url"

# Authentication (future implementation)
NEXTAUTH_SECRET="your-secret-key"
NEXTAUTH_URL="http://localhost:3000"

# File Upload (future implementation)
UPLOADTHING_SECRET="your-uploadthing-secret"
UPLOADTHING_APP_ID="your-app-id"
```

## 📁 Project Structure

```
src/
├── app/                    # Next.js 14 App Router
│   ├── layout.tsx         # Root layout with theme provider
│   ├── page.tsx           # Main editor page
│   ├── blog/              # Blog listing and posts
│   ├── legal/             # Legal pages
│   └── globals.css        # Global styles
├── components/
│   ├── ui/                # Reusable UI components
│   │   ├── Button.tsx     # Glassmorphism buttons
│   │   ├── Input.tsx      # Form inputs
│   │   ├── Card.tsx       # Content cards
│   │   └── ThemeToggle.tsx # Theme switcher
│   ├── editor/            # Editor-specific components
│   │   ├── BlockEditor.tsx # Main editor
│   │   ├── TitleInput.tsx  # Project title input
│   │   ├── Toolbar.tsx     # Editor toolbar
│   │   └── blocks/         # Content block types
│   └── layout/            # Layout components
│       ├── Header.tsx     # Navigation
│       ├── Footer.tsx     # Footer with links
│       └── Sidebar.tsx    # Content sidebar
├── lib/                   # Utilities and configurations
├── styles/               # Additional stylesheets
└── types/                # TypeScript type definitions
```

## 🎨 Design System

### Color Palette

```css
/* Dark Theme */
--bg-primary: #0a0a0b;
--bg-secondary: #141517;
--accent-primary: #00ff88;
--accent-secondary: #0066ff;
--accent-danger: #ff3366;

/* Light Theme */
--bg-primary: #f5f7fa;
--bg-secondary: #ffffff;
--accent-primary: #00cc6a;
--accent-secondary: #0066ff;
--accent-danger: #ff3366;
```

### Typography

```css
/* Headings */
font-family: 'Inter', sans-serif;
font-weight: 600; /* Semi-bold */

/* Body Text */
font-family: 'Inter', sans-serif;
font-weight: 400;
line-height: 1.6;

/* Code */
font-family: 'JetBrains Mono', monospace;
```

### Components

All components follow the glassmorphism design pattern with:
- `backdrop-filter: blur(20px)`
- Subtle borders and shadows
- Smooth hover transitions
- Consistent border radius (12px-24px)

## 📝 Usage

### Creating Content

1. **Start a new project**
   - Click the title input to name your project
   - Begin typing in the editor area

2. **Add content blocks**
   - Type `/` for slash commands
   - Use toolbar for formatting
   - Drag blocks to reorder

3. **Formatting options**
   - **Bold**: Ctrl/Cmd + B
   - **Italic**: Ctrl/Cmd + I  
   - **Code**: Ctrl/Cmd + E
   - **Headings**: # ## ###

4. **Save and publish**
   - Auto-save keeps your work safe
   - Click "Publish" when ready to share

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + B` | Bold text |
| `Ctrl/Cmd + I` | Italic text |
| `Ctrl/Cmd + E` | Inline code |
| `Ctrl/Cmd + K` | Insert link |
| `Ctrl/Cmd + /` | Show all commands |
| `Ctrl/Cmd + S` | Save draft |
| `Ctrl/Cmd + Enter` | Publish |

## 🛠️ Development

### Available Scripts

```bash
# Development
npm run dev          # Start development server
npm run build        # Build for production
npm run start        # Start production server
npm run lint         # Run ESLint
npm run type-check   # Run TypeScript check

# Testing (future implementation)
npm run test         # Run tests
npm run test:watch   # Run tests in watch mode
npm run test:coverage # Generate coverage report
```

### Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Code Style

- Use TypeScript for all components
- Follow the existing component patterns
- Maintain the glassmorphism design system
- Write descriptive commit messages
- Add JSDoc comments for complex functions

## 🚀 Deployment

### Vercel (Recommended)

1. **Connect to Vercel**
   ```bash
   npm i -g vercel
   vercel
   ```

2. **Automatic deployment**
   - Push to main branch triggers deployment
   - Preview deployments for pull requests

### Alternative Platforms

- **Netlify**: Drag & drop build folder
- **Railway**: Connect GitHub repository  
- **DigitalOcean**: Use App Platform

### Environment Variables

Set these in your deployment platform:

```env
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://yourdomain.com
```

## 📊 Performance

### Core Web Vitals Targets
- **First Contentful Paint**: < 2s
- **Largest Contentful Paint**: < 2.5s  
- **Cumulative Layout Shift**: < 0.1
- **First Input Delay**: < 100ms

### Optimization Features
- Image optimization with Next.js
- CSS-in-JS with minimal runtime
- Code splitting by route
- Lazy loading for heavy components

## 🔧 Customization

### Themes

Extend the theme system in `src/lib/theme.ts`:

```typescript
export const customTheme = {
  colors: {
    primary: '#your-color',
    secondary: '#your-color',
  },
  fonts: {
    heading: 'Your Font',
    body: 'Your Font',
  }
}
```

### Content Blocks

Add new block types in `src/components/editor/blocks/`:

```typescript
export const CustomBlock: React.FC<BlockProps> = ({ content, onChange }) => {
  return (
    <div className="custom-block">
      {/* Your block implementation */}
    </div>
  )
}
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🤝 Support

- 📖 [Documentation](https://docs.yourproject.com)
- 💬 [Discord Community](https://discord.gg/yourproject)
- 🐛 [Issue Tracker](https://github.com/yourusername/futuristic-blog-cms/issues)
- 📧 [Email Support](mailto:support@yourproject.com)

## 🙏 Acknowledgments

- Design inspiration from Notion and Linear
- Glassmorphism trend and modern web design
- Next.js and Vercel teams for amazing tools
- Open source community for incredible libraries

## 🗺️ Roadmap

### Version 1.0 (Current)
- [x] Basic editor functionality
- [x] Theme toggle system
- [x] Responsive design
- [x] Content blocks (text, headings, lists)

### Version 1.1 (Next)
- [ ] Image upload and management
- [ ] Advanced formatting options
- [ ] Export functionality
- [ ] Search and filtering

### Version 2.0 (Future)
- [ ] Multi-user collaboration
- [ ] Comments and suggestions
- [ ] API for headless CMS
- [ ] Plugin system

---

<div align="center">
  <strong>Built with ❤️ and ☕ for the modern web</strong>
  <br>
  <sub>Star ⭐ this repo if you find it helpful!</sub>
</div>