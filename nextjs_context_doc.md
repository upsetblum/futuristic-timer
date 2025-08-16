# 📋 Context Document - Next.js Project Migration

## 🎯 Project Overview

**Original Project:** Futuristic Timer Application  
**Target Project:** Blog CMS Platform (Next.js)  
**MVP Goal:** Notion-like blog editor with modern UI design  

---

## 🔄 Design System Migration

### Typography Changes
- **Current:** Inter + JetBrains Mono
- **Target:** 
  - Primary font: **Semi-bold** weight (not too heavy)
  - Title font: **More prominent** styling for project titles
  - Maintain futuristic aesthetic but readable for content

### UI Components to Keep
- ✅ Glassmorphism effects
- ✅ Dark/Light theme toggle
- ✅ Modern button animations
- ✅ Progress indicators (adapted for content)
- ✅ Gradient backgrounds
- ✅ Card-based layouts

---

## 🗑️ Elements to Remove

### Timer-Specific Components
- ❌ "Choose Timer Type" section (Pomodoro/Custom buttons)
- ❌ Circular progress ring
- ❌ Timer display (25:00)
- ❌ +/- minute adjustment buttons
- ❌ Timer control buttons (Start/Pause/Reset)
- ❌ Keyboard shortcuts for timer
- ❌ Timer completion notifications

---

## 🔧 UI Modifications Required

### 1. Header Section
```markdown
**Before:** "Futuristic Timer" + subtitle
**After:** Project title input with prominent typography
- Large, bold title input field
- Placeholder: "Untitled Project"
- Focus on typography hierarchy
```

### 2. Main Content Area
```markdown
**Before:** Timer display with controls
**After:** Blog editor interface
- Rich text editor (Notion-like)
- Block-based content system
- Drag & drop functionality
- Content blocks: text, headings, images, lists
```

### 3. Action Buttons
```markdown
**Before:** Start/Pause/Reset timer buttons
**After:** Content management buttons
- Primary: "Start Writing" or "Publish"
- Secondary: "Save Draft", "Preview"
- Maintain same glassmorphism button style
```

---

## 🎨 Design System Specifications

### Color Palette (Keep Current)
```css
/* Dark Theme */
--bg-primary: #0a0a0b
--bg-secondary: #141517
--accent-primary: #00ff88
--accent-secondary: #0066ff

/* Light Theme */
--bg-primary: #f5f7fa
--bg-secondary: #ffffff
--accent-primary: #00cc6a
--accent-secondary: #0066ff
```

### Typography Scale
```css
/* Title Input */
font-size: 2.5rem → 3rem
font-weight: 600 (semi-bold)
letter-spacing: -0.03em

/* Content Text */
font-size: 1.1rem
font-weight: 400
line-height: 1.6

/* UI Labels */
font-size: 0.9rem
font-weight: 500
text-transform: uppercase
```

---

## 🛠️ Next.js Architecture

### File Structure
```
src/
├── app/
│   ├── layout.tsx           # Root layout with theme provider
│   ├── page.tsx             # Main editor page
│   ├── blog/
│   │   └── page.tsx         # Blog listing page
│   └── legal/
│       └── page.tsx         # Legal page
├── components/
│   ├── ui/
│   │   ├── Button.tsx       # Reuse glassmorphism buttons
│   │   ├── Input.tsx        # Title input component
│   │   ├── ThemeToggle.tsx  # Keep current theme toggle
│   │   └── Card.tsx         # Reuse current card design
│   ├── editor/
│   │   ├── BlockEditor.tsx  # Main editor component
│   │   ├── TitleInput.tsx   # Project title input
│   │   └── Toolbar.tsx      # Editor toolbar
│   └── layout/
│       ├── Header.tsx       # Navigation header
│       └── Footer.tsx       # Footer with legal links
└── styles/
    ├── globals.css          # Keep current CSS variables
    └── components.css       # Component-specific styles
```

### Key Features to Implement

#### 1. Blog Editor (Notion-like)
```markdown
**Core Features:**
- Block-based editing system
- Real-time content preview
- Drag & drop reordering
- Slash commands (/)
- Auto-save functionality

**Block Types:**
- Text paragraph
- Headings (H1, H2, H3)
- Bulleted lists
- Numbered lists
- Code blocks
- Images
- Dividers
```

#### 2. Content Management
```markdown
**Features:**
- Draft/Published states
- Content metadata
- Tag system
- Search functionality
- Export options (Markdown, PDF)
```

#### 3. Responsive Design
```markdown
**Breakpoints:** (Keep current)
- Mobile: < 600px
- Tablet: 600px - 1024px
- Desktop: > 1024px

**Adaptations:**
- Mobile-first editor
- Touch-friendly interactions
- Collapsible sidebars
```

---

## 🔗 Navigation & Footer

### Header Navigation
```markdown
**Left Side:**
- Logo/Brand name
- Project title (if editing)

**Right Side:**
- Theme toggle (keep current)
- User avatar/menu
- Publish button
```

### Footer Structure
```markdown
**Sections:**
1. Brand & Description
2. Product Links
   - Features
   - Documentation
   - API
3. Legal & Policies
   - Privacy Policy
   - Terms of Service
   - Cookie Policy
4. Concept Blog
   - Latest posts
   - About
   - Contact

**Style:** Maintain glassmorphism with reduced opacity
```

---

## 📱 Component Reusability

### From Timer to CMS
```markdown
**Reusable Components:**
✅ Theme toggle system
✅ Glassmorphism card containers
✅ Button component library
✅ Input field styling
✅ Status/notification system
✅ Keyboard shortcut system (adapted)
✅ Progress indicators (for saving/loading)

**New Components Needed:**
- Rich text editor
- Block management system
- Content sidebar
- Publishing workflow
- Media upload system
```

---

## 🚀 Implementation Priority

### Phase 1: Foundation 
1. Next.js project setup
2. Migrate design system
3. Implement theme toggle
4. Create basic layout structure

### Phase 2: Core Editor 
1. Title input component
2. Basic text editor
3. Block system foundation
4. Save/load functionality

### Phase 3: Advanced Features 
1. Rich content blocks
2. Drag & drop
3. Publishing system
4. Footer & legal pages

### Phase 4: Polish 
1. Performance optimization
2. Mobile responsiveness
3. User testing & feedback
4. Documentation

---

## 🎯 Success Metrics

### MVP Requirements
- [ ] Notion-like editing experience
- [ ] Clean, modern UI (maintaining current aesthetic)
- [ ] Theme toggle functionality
- [ ] Mobile responsive design
- [ ] Draft/publish workflow
- [ ] Legal pages implementation
- [ ] Blog concept pages

### Performance Targets
- First Contentful Paint: < 2s
- Largest Contentful Paint: < 2.5s
- Cumulative Layout Shift: < 0.1
- Time to Interactive: < 3s

---

## 📝 Development Notes

### Technology Stack
```markdown
**Frontend:**
- Next.js 14 (App Router)
- TypeScript
- Tailwind CSS (for utility classes)
- Custom CSS (keep current design system)

**Content Management:**
- Local state management (initial)
- Future: Database integration

**Deployment:**
- Vercel (recommended for Next.js)
- GitHub Pages alternative setup
```

### Accessibility Considerations
- Maintain keyboard navigation
- Proper ARIA labels
- Color contrast compliance
- Screen reader optimization
- Focus management in editor

---

*This document serves as the complete migration guide from the futuristic timer to a modern blog CMS platform while preserving the unique design aesthetic and user experience patterns.*