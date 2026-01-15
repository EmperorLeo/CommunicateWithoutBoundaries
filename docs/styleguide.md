# Style Guide

**Document Version:** 1.0
**Last Updated:** 2026-01-14

---

## Table of Contents

1. [Design Philosophy](#design-philosophy)
2. [Color System](#color-system)
3. [Typography](#typography)
4. [Glassmorphism Foundation](#glassmorphism-foundation)
5. [Component Library](#component-library)
6. [Custom SVG Elements](#custom-svg-elements)
7. [Animation Guidelines](#animation-guidelines)
8. [Responsive Design](#responsive-design)
9. [Accessibility](#accessibility)
10. [Code Examples](#code-examples)

---

## Design Philosophy

### Core Principles

1. **Depth Through Transparency**: Use glassmorphism to create visual hierarchy and depth without heavy shadows
2. **Isometric Perspective**: SVG elements (road, stars, nodes) use consistent isometric angles for 3D effect
3. **Fluid Motion**: Subtle animations enhance interactivity without distraction
4. **Progressive Disclosure**: Complex information revealed through interaction, not overwhelming upfront
5. **Language-Neutral**: Visual design should work across all RTL/LTR languages

### Visual Metaphor

The "learning path" metaphor uses a winding road visualization to represent progress. This creates:
- Clear sense of journey and achievement
- Natural representation of prerequisites (paths converging/diverging)
- Gamification through visible progress and mastery stars

---

## Color System

### Base Palette

```css
:root {
  /* Primary - Deep indigo gradient base */
  --color-primary-50: #eef2ff;
  --color-primary-100: #e0e7ff;
  --color-primary-200: #c7d2fe;
  --color-primary-300: #a5b4fc;
  --color-primary-400: #818cf8;
  --color-primary-500: #6366f1;
  --color-primary-600: #4f46e5;
  --color-primary-700: #4338ca;
  --color-primary-800: #3730a3;
  --color-primary-900: #312e81;

  /* Secondary - Warm coral accent */
  --color-secondary-50: #fff7ed;
  --color-secondary-100: #ffedd5;
  --color-secondary-200: #fed7aa;
  --color-secondary-300: #fdba74;
  --color-secondary-400: #fb923c;
  --color-secondary-500: #f97316;
  --color-secondary-600: #ea580c;
  --color-secondary-700: #c2410c;
  --color-secondary-800: #9a3412;
  --color-secondary-900: #7c2d12;

  /* Neutral - Cool gray */
  --color-neutral-50: #f8fafc;
  --color-neutral-100: #f1f5f9;
  --color-neutral-200: #e2e8f0;
  --color-neutral-300: #cbd5e1;
  --color-neutral-400: #94a3b8;
  --color-neutral-500: #64748b;
  --color-neutral-600: #475569;
  --color-neutral-700: #334155;
  --color-neutral-800: #1e293b;
  --color-neutral-900: #0f172a;

  /* Semantic Colors */
  --color-success: #10b981;
  --color-success-light: #d1fae5;
  --color-warning: #f59e0b;
  --color-warning-light: #fef3c7;
  --color-error: #ef4444;
  --color-error-light: #fee2e2;
  --color-info: #3b82f6;
  --color-info-light: #dbeafe;

  /* Mastery Level Colors */
  --mastery-1: #94a3b8; /* Gray - Introduced */
  --mastery-2: #a78bfa; /* Purple - Recognized */
  --mastery-3: #60a5fa; /* Blue - Practiced */
  --mastery-4: #34d399; /* Green - Confident */
  --mastery-5: #fbbf24; /* Gold - Mastered */
}
```

### Background Gradients

```css
/* Main app background - deep space feel */
.bg-app {
  background: linear-gradient(135deg, #0f0c29 0%, #302b63 50%, #24243e 100%);
}

/* Alternative lighter background */
.bg-app-light {
  background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
}

/* Learning dashboard background */
.bg-learning {
  background: linear-gradient(180deg, #1e1b4b 0%, #312e81 50%, #1e1b4b 100%);
}
```

---

## Typography

### Font Stack

```css
:root {
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
  --font-display: 'Lexend', var(--font-sans);
  --font-mono: 'JetBrains Mono', 'Fira Code', monospace;
}
```

### Type Scale

| Name | Size | Weight | Line Height | Use Case |
|------|------|--------|-------------|----------|
| `display-xl` | 4rem (64px) | 700 | 1.1 | Hero sections |
| `display-lg` | 3rem (48px) | 700 | 1.2 | Page titles |
| `display-md` | 2.25rem (36px) | 600 | 1.2 | Section headers |
| `heading-lg` | 1.875rem (30px) | 600 | 1.3 | Card titles |
| `heading-md` | 1.5rem (24px) | 600 | 1.4 | Subsection headers |
| `heading-sm` | 1.25rem (20px) | 500 | 1.4 | Widget titles |
| `body-lg` | 1.125rem (18px) | 400 | 1.6 | Lead paragraphs |
| `body-md` | 1rem (16px) | 400 | 1.6 | Default body text |
| `body-sm` | 0.875rem (14px) | 400 | 1.5 | Secondary text |
| `caption` | 0.75rem (12px) | 500 | 1.4 | Labels, metadata |

### Implementation

```tsx
// Tailwind config extension
const typography = {
  'display-xl': ['4rem', { lineHeight: '1.1', fontWeight: '700' }],
  'display-lg': ['3rem', { lineHeight: '1.2', fontWeight: '700' }],
  'display-md': ['2.25rem', { lineHeight: '1.2', fontWeight: '600' }],
  'heading-lg': ['1.875rem', { lineHeight: '1.3', fontWeight: '600' }],
  'heading-md': ['1.5rem', { lineHeight: '1.4', fontWeight: '600' }],
  'heading-sm': ['1.25rem', { lineHeight: '1.4', fontWeight: '500' }],
  'body-lg': ['1.125rem', { lineHeight: '1.6', fontWeight: '400' }],
  'body-md': ['1rem', { lineHeight: '1.6', fontWeight: '400' }],
  'body-sm': ['0.875rem', { lineHeight: '1.5', fontWeight: '400' }],
  'caption': ['0.75rem', { lineHeight: '1.4', fontWeight: '500' }],
};
```

---

## Glassmorphism Foundation

### Core Glass Effect

Glassmorphism creates depth through:
1. Semi-transparent backgrounds
2. Blur effects
3. Subtle borders
4. Carefully placed shadows

```css
/* Base glass panel */
.glass {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(12px);
  -webkit-backdrop-filter: blur(12px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 16px;
}

/* Elevated glass - more prominent */
.glass-elevated {
  background: rgba(255, 255, 255, 0.08);
  backdrop-filter: blur(16px);
  -webkit-backdrop-filter: blur(16px);
  border: 1px solid rgba(255, 255, 255, 0.15);
  border-radius: 20px;
  box-shadow:
    0 8px 32px rgba(0, 0, 0, 0.3),
    inset 0 1px 0 rgba(255, 255, 255, 0.1);
}

/* Subtle glass - for nested elements */
.glass-subtle {
  background: rgba(255, 255, 255, 0.03);
  backdrop-filter: blur(8px);
  -webkit-backdrop-filter: blur(8px);
  border: 1px solid rgba(255, 255, 255, 0.05);
  border-radius: 12px;
}

/* Interactive glass - for buttons, inputs */
.glass-interactive {
  background: rgba(255, 255, 255, 0.05);
  backdrop-filter: blur(10px);
  -webkit-backdrop-filter: blur(10px);
  border: 1px solid rgba(255, 255, 255, 0.1);
  border-radius: 12px;
  transition: all 0.2s ease;
}

.glass-interactive:hover {
  background: rgba(255, 255, 255, 0.1);
  border-color: rgba(255, 255, 255, 0.2);
  transform: translateY(-1px);
}

.glass-interactive:active {
  transform: translateY(0);
  background: rgba(255, 255, 255, 0.08);
}
```

### Glass Tints

For colored glass panels (achievements, progress indicators):

```css
/* Primary tinted glass */
.glass-primary {
  background: linear-gradient(
    135deg,
    rgba(99, 102, 241, 0.15) 0%,
    rgba(99, 102, 241, 0.05) 100%
  );
  backdrop-filter: blur(12px);
  border: 1px solid rgba(99, 102, 241, 0.2);
}

/* Success tinted glass */
.glass-success {
  background: linear-gradient(
    135deg,
    rgba(16, 185, 129, 0.15) 0%,
    rgba(16, 185, 129, 0.05) 100%
  );
  backdrop-filter: blur(12px);
  border: 1px solid rgba(16, 185, 129, 0.2);
}

/* Warning tinted glass */
.glass-warning {
  background: linear-gradient(
    135deg,
    rgba(245, 158, 11, 0.15) 0%,
    rgba(245, 158, 11, 0.05) 100%
  );
  backdrop-filter: blur(12px);
  border: 1px solid rgba(245, 158, 11, 0.2);
}
```

---

## Component Library

### Buttons

#### Primary Button

```tsx
interface ButtonProps {
  variant: 'primary' | 'secondary' | 'ghost' | 'danger';
  size: 'sm' | 'md' | 'lg';
  disabled?: boolean;
  loading?: boolean;
  children: React.ReactNode;
}

// Primary button styles
const primaryButton = `
  bg-gradient-to-r from-primary-500 to-primary-600
  hover:from-primary-400 hover:to-primary-500
  active:from-primary-600 active:to-primary-700
  text-white font-medium
  shadow-lg shadow-primary-500/25
  hover:shadow-xl hover:shadow-primary-500/30
  transition-all duration-200
  disabled:opacity-50 disabled:cursor-not-allowed
`;

// Secondary button (glass)
const secondaryButton = `
  glass-interactive
  text-white font-medium
  hover:bg-white/10
`;

// Ghost button
const ghostButton = `
  bg-transparent
  text-neutral-300
  hover:text-white hover:bg-white/5
  transition-colors duration-200
`;

// Size variants
const sizes = {
  sm: 'px-3 py-1.5 text-sm rounded-lg',
  md: 'px-4 py-2 text-base rounded-xl',
  lg: 'px-6 py-3 text-lg rounded-xl',
};
```

### Cards

#### Glass Card

```tsx
const GlassCard = ({ children, className, elevated = false }) => (
  <div className={`
    ${elevated ? 'glass-elevated' : 'glass'}
    p-6
    ${className}
  `}>
    {children}
  </div>
);

// Usage
<GlassCard elevated>
  <h3 className="heading-md text-white mb-2">Bengali Basics</h3>
  <p className="body-md text-neutral-300">Continue your journey...</p>
</GlassCard>
```

#### Language Card

```tsx
const LanguageCard = ({ language, progress, isActive }) => (
  <div className={`
    glass-interactive cursor-pointer
    p-6 flex items-center gap-4
    ${isActive ? 'ring-2 ring-primary-400/50' : ''}
  `}>
    <span className="text-4xl">{language.flagEmoji}</span>
    <div className="flex-1">
      <h3 className="heading-sm text-white">{language.name}</h3>
      <p className="caption text-neutral-400">{language.nativeName}</p>
    </div>
    <div className="text-right">
      <span className="body-lg text-primary-400 font-semibold">
        {progress}%
      </span>
      <ProgressBar value={progress} className="w-24 mt-1" />
    </div>
  </div>
);
```

### Inputs

#### Text Input

```tsx
const Input = ({ label, error, ...props }) => (
  <div className="space-y-1">
    {label && (
      <label className="caption text-neutral-300 block">{label}</label>
    )}
    <input
      className={`
        w-full px-4 py-3
        glass-interactive
        text-white placeholder-neutral-500
        focus:outline-none focus:ring-2 focus:ring-primary-400/50
        ${error ? 'border-error ring-1 ring-error/50' : ''}
      `}
      {...props}
    />
    {error && (
      <p className="caption text-error">{error}</p>
    )}
  </div>
);
```

### Progress Indicators

#### Progress Bar

```tsx
const ProgressBar = ({ value, size = 'md', showLabel = false }) => {
  const heights = { sm: 'h-1', md: 'h-2', lg: 'h-3' };

  return (
    <div className="relative">
      <div className={`
        ${heights[size]} rounded-full
        bg-white/10 overflow-hidden
      `}>
        <div
          className="h-full rounded-full bg-gradient-to-r from-primary-400 to-primary-500
                     transition-all duration-500 ease-out"
          style={{ width: `${value}%` }}
        />
      </div>
      {showLabel && (
        <span className="caption text-neutral-400 absolute right-0 -top-5">
          {value}%
        </span>
      )}
    </div>
  );
};
```

### Navigation

#### Top Navigation

```tsx
const Navigation = () => (
  <nav className="glass-elevated fixed top-0 left-0 right-0 z-50 h-16">
    <div className="max-w-7xl mx-auto px-4 h-full flex items-center justify-between">
      {/* Logo */}
      <div className="flex items-center gap-2">
        <Logo className="h-8 w-8" />
        <span className="heading-sm text-white">App</span>
      </div>

      {/* Center: Current Role Selector */}
      <RoleSelector />

      {/* Right: Actions */}
      <div className="flex items-center gap-4">
        <NotificationBell />
        <MessageIcon />
        <ProfileDropdown />
      </div>
    </div>
  </nav>
);
```

### Modals

```tsx
const Modal = ({ isOpen, onClose, title, children }) => (
  <AnimatePresence>
    {isOpen && (
      <>
        {/* Backdrop */}
        <motion.div
          initial={{ opacity: 0 }}
          animate={{ opacity: 1 }}
          exit={{ opacity: 0 }}
          className="fixed inset-0 bg-black/60 backdrop-blur-sm z-40"
          onClick={onClose}
        />

        {/* Modal */}
        <motion.div
          initial={{ opacity: 0, scale: 0.95, y: 20 }}
          animate={{ opacity: 1, scale: 1, y: 0 }}
          exit={{ opacity: 0, scale: 0.95, y: 20 }}
          className="fixed inset-0 flex items-center justify-center z-50 p-4"
        >
          <div className="glass-elevated max-w-lg w-full max-h-[90vh] overflow-auto">
            <div className="p-6 border-b border-white/10">
              <h2 className="heading-md text-white">{title}</h2>
            </div>
            <div className="p-6">
              {children}
            </div>
          </div>
        </motion.div>
      </>
    )}
  </AnimatePresence>
);
```

---

## Custom SVG Elements

### Isometric Perspective

All custom SVG elements use a consistent isometric projection:
- X-axis: 30° from horizontal
- Y-axis: 30° from horizontal (opposite direction)
- Z-axis: Vertical

```tsx
// Isometric transform helper
const ISOMETRIC_TRANSFORM = 'matrix(0.866, 0.5, -0.866, 0.5, 0, 0)';
```

### Progress Road SVG

The winding road is composed of modular segments that can be assembled:

```tsx
// Road segment types
type RoadSegment =
  | 'straight'      // Straight section
  | 'curve-left'    // Curves left
  | 'curve-right'   // Curves right
  | 'fork'          // Diverges into two paths
  | 'merge';        // Two paths converge

// Base road segment component
const RoadSegmentSVG = ({ type, position }: { type: RoadSegment; position: [number, number] }) => {
  const [x, y] = position;

  // Common road styling
  const roadStyle = {
    fill: 'url(#road-gradient)',
    stroke: 'rgba(255, 255, 255, 0.2)',
    strokeWidth: 2,
  };

  const edgeStyle = {
    fill: 'none',
    stroke: '#fbbf24',
    strokeWidth: 3,
    strokeDasharray: '8 6',
  };

  return (
    <g transform={`translate(${x}, ${y})`}>
      {/* Road surface with isometric depth */}
      <path d={getRoadPath(type)} style={roadStyle} />

      {/* Yellow edge markers */}
      <path d={getEdgePath(type)} style={edgeStyle} />

      {/* 3D depth effect - side of road */}
      <path d={getDepthPath(type)} fill="rgba(0, 0, 0, 0.3)" />
    </g>
  );
};

// Gradient definition for road texture
const RoadGradientDef = () => (
  <defs>
    <linearGradient id="road-gradient" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stopColor="#374151" />
      <stop offset="50%" stopColor="#4b5563" />
      <stop offset="100%" stopColor="#374151" />
    </linearGradient>
  </defs>
);
```

### Lesson Node SVG

```tsx
interface LessonNodeProps {
  status: 'locked' | 'available' | 'in_progress' | 'completed';
  lessonType: 'new_vocab' | 'review' | 'unit_check' | 'epic_check';
  masteryStars?: 1 | 2 | 3 | 4 | 5;
  position: [number, number];
}

const LessonNodeSVG = ({ status, lessonType, masteryStars, position }: LessonNodeProps) => {
  const [x, y] = position;

  // Node sizes based on type
  const sizes = {
    new_vocab: 40,
    review: 35,
    unit_check: 50,
    epic_check: 60,
  };

  const size = sizes[lessonType];

  return (
    <g transform={`translate(${x}, ${y})`}>
      {/* Isometric platform/base */}
      <ellipse
        cx={0} cy={10}
        rx={size * 0.6} ry={size * 0.25}
        fill="rgba(0, 0, 0, 0.3)"
      />

      {/* Main node circle with 3D effect */}
      <circle
        cx={0} cy={0} r={size / 2}
        fill={getNodeFill(status)}
        stroke={getNodeStroke(status)}
        strokeWidth={3}
      />

      {/* Inner highlight for 3D depth */}
      <ellipse
        cx={-size * 0.15} cy={-size * 0.15}
        rx={size * 0.25} ry={size * 0.2}
        fill="rgba(255, 255, 255, 0.2)"
      />

      {/* Status icon overlay */}
      {status === 'locked' && <LockIcon size={size * 0.5} />}
      {status === 'in_progress' && <PlayIcon size={size * 0.4} />}
      {status === 'completed' && masteryStars && (
        <MasteryStarsSVG count={masteryStars} size={size * 0.3} />
      )}

      {/* Lesson type indicator */}
      {lessonType === 'epic_check' && (
        <CrownIcon className="absolute -top-4" size={20} />
      )}
    </g>
  );
};

// Node fill colors based on status
const getNodeFill = (status: string) => ({
  locked: 'url(#locked-gradient)',
  available: 'url(#available-gradient)',
  in_progress: 'url(#progress-gradient)',
  completed: 'url(#completed-gradient)',
}[status]);
```

### 3D Mastery Stars

```tsx
interface MasteryStarsProps {
  count: 1 | 2 | 3 | 4 | 5;
  size?: number;
}

const MasteryStarsSVG = ({ count, size = 24 }: MasteryStarsProps) => {
  // Star positions in semi-circle above node
  const positions = [
    [0, 0],                                    // 1 star
    [-size * 0.7, 0], [size * 0.7, 0],         // 2 stars
    [-size, 0], [0, -size * 0.3], [size, 0],   // 3 stars
    // etc...
  ];

  return (
    <g className="mastery-stars">
      {Array.from({ length: count }).map((_, i) => (
        <Star3D
          key={i}
          position={positions[count - 1][i] || [0, 0]}
          size={size}
          delay={i * 0.1}
        />
      ))}
    </g>
  );
};

// Individual 3D star
const Star3D = ({ position, size, delay }) => {
  const [x, y] = position;

  return (
    <g transform={`translate(${x}, ${y})`}>
      {/* Star shadow */}
      <ellipse
        cx={0} cy={size * 0.5}
        rx={size * 0.4} ry={size * 0.15}
        fill="rgba(0, 0, 0, 0.2)"
      />

      {/* Star body with gradient */}
      <path
        d={getStarPath(size)}
        fill="url(#star-gold-gradient)"
        stroke="#f59e0b"
        strokeWidth={1}
      />

      {/* Highlight for 3D effect */}
      <path
        d={getStarHighlightPath(size)}
        fill="rgba(255, 255, 255, 0.3)"
      />
    </g>
  );
};

// Star gradient definition
const StarGradientDef = () => (
  <defs>
    <linearGradient id="star-gold-gradient" x1="0%" y1="0%" x2="100%" y2="100%">
      <stop offset="0%" stopColor="#fde047" />
      <stop offset="50%" stopColor="#fbbf24" />
      <stop offset="100%" stopColor="#f59e0b" />
    </linearGradient>
  </defs>
);

// 5-point star path generator
const getStarPath = (size: number): string => {
  const points = 5;
  const outerRadius = size / 2;
  const innerRadius = outerRadius * 0.4;

  let path = '';
  for (let i = 0; i < points * 2; i++) {
    const radius = i % 2 === 0 ? outerRadius : innerRadius;
    const angle = (i * Math.PI) / points - Math.PI / 2;
    const x = Math.cos(angle) * radius;
    const y = Math.sin(angle) * radius;
    path += `${i === 0 ? 'M' : 'L'} ${x} ${y} `;
  }
  return path + 'Z';
};
```

### Lock Icon SVG

```tsx
const LockIcon = ({ size = 24 }) => (
  <g className="lock-icon">
    {/* Lock body with 3D depth */}
    <rect
      x={-size * 0.3} y={-size * 0.1}
      width={size * 0.6} height={size * 0.5}
      rx={size * 0.08}
      fill="url(#lock-body-gradient)"
      stroke="rgba(255, 255, 255, 0.2)"
      strokeWidth={1}
    />

    {/* Lock shackle */}
    <path
      d={`
        M ${-size * 0.2} ${-size * 0.1}
        V ${-size * 0.3}
        A ${size * 0.2} ${size * 0.2} 0 1 1 ${size * 0.2} ${-size * 0.3}
        V ${-size * 0.1}
      `}
      fill="none"
      stroke="url(#lock-shackle-gradient)"
      strokeWidth={size * 0.1}
      strokeLinecap="round"
    />

    {/* Keyhole */}
    <circle
      cx={0} cy={size * 0.1}
      r={size * 0.08}
      fill="rgba(0, 0, 0, 0.5)"
    />
  </g>
);
```

### Complete Road View Assembly

```tsx
interface ProgressRoadProps {
  syllabus: Syllabus;
  userProgress: UserProgress;
}

const ProgressRoad = ({ syllabus, userProgress }: ProgressRoadProps) => {
  const pathData = generateRoadPath(syllabus);

  return (
    <svg
      viewBox="0 0 1200 2400"
      className="w-full h-auto"
      style={{ minHeight: '100vh' }}
    >
      {/* Gradient definitions */}
      <RoadGradientDef />
      <StarGradientDef />
      <NodeGradientDefs />

      {/* Decorative background elements */}
      <BackgroundDecorations />

      {/* Road segments */}
      <g className="road-layer">
        {pathData.segments.map((segment, i) => (
          <RoadSegmentSVG
            key={i}
            type={segment.type}
            position={segment.position}
          />
        ))}
      </g>

      {/* Lesson nodes */}
      <g className="nodes-layer">
        {syllabus.lessons.map((lesson) => (
          <LessonNodeSVG
            key={lesson.id}
            status={getLessonStatus(lesson, userProgress)}
            lessonType={lesson.type}
            masteryStars={userProgress.lessons[lesson.id]?.masteryStars}
            position={pathData.nodePositions[lesson.id]}
          />
        ))}
      </g>

      {/* Current position indicator */}
      <CurrentPositionMarker
        position={pathData.nodePositions[userProgress.currentLessonId]}
      />
    </svg>
  );
};
```

---

## Animation Guidelines

### Principles

1. **Purpose**: Animations should guide attention and provide feedback
2. **Subtlety**: Keep animations short (150-300ms) and understated
3. **Performance**: Use `transform` and `opacity` for GPU acceleration
4. **Reduced Motion**: Respect `prefers-reduced-motion`

### Standard Durations

```css
:root {
  --duration-instant: 100ms;
  --duration-fast: 150ms;
  --duration-normal: 250ms;
  --duration-slow: 400ms;
  --duration-slower: 600ms;
}
```

### Standard Easings

```css
:root {
  --ease-out: cubic-bezier(0.16, 1, 0.3, 1);
  --ease-in-out: cubic-bezier(0.65, 0, 0.35, 1);
  --ease-spring: cubic-bezier(0.34, 1.56, 0.64, 1);
  --ease-bounce: cubic-bezier(0.34, 1.8, 0.64, 1);
}
```

### Common Animations

```tsx
// Framer Motion variants

// Fade in from below
const fadeInUp = {
  initial: { opacity: 0, y: 20 },
  animate: { opacity: 1, y: 0 },
  exit: { opacity: 0, y: 20 },
  transition: { duration: 0.25, ease: [0.16, 1, 0.3, 1] }
};

// Scale in
const scaleIn = {
  initial: { opacity: 0, scale: 0.95 },
  animate: { opacity: 1, scale: 1 },
  exit: { opacity: 0, scale: 0.95 },
  transition: { duration: 0.2, ease: [0.16, 1, 0.3, 1] }
};

// Stagger children
const staggerContainer = {
  animate: {
    transition: {
      staggerChildren: 0.05,
      delayChildren: 0.1
    }
  }
};

// Star collection animation (for completing lessons)
const starCollect = {
  initial: { scale: 0, rotate: -180 },
  animate: {
    scale: 1,
    rotate: 0,
    transition: {
      type: 'spring',
      stiffness: 400,
      damping: 15
    }
  }
};

// Road reveal animation
const roadReveal = {
  initial: { pathLength: 0 },
  animate: {
    pathLength: 1,
    transition: { duration: 1.5, ease: 'easeInOut' }
  }
};
```

### Reduced Motion

```tsx
// Hook for respecting user preference
const usePrefersReducedMotion = () => {
  const [prefersReducedMotion, setPrefersReducedMotion] = useState(false);

  useEffect(() => {
    const query = window.matchMedia('(prefers-reduced-motion: reduce)');
    setPrefersReducedMotion(query.matches);

    const listener = (e: MediaQueryListEvent) => {
      setPrefersReducedMotion(e.matches);
    };

    query.addEventListener('change', listener);
    return () => query.removeEventListener('change', listener);
  }, []);

  return prefersReducedMotion;
};

// Usage
const AnimatedComponent = ({ children }) => {
  const prefersReducedMotion = usePrefersReducedMotion();

  return (
    <motion.div
      initial={prefersReducedMotion ? false : { opacity: 0, y: 20 }}
      animate={{ opacity: 1, y: 0 }}
      transition={{ duration: prefersReducedMotion ? 0 : 0.25 }}
    >
      {children}
    </motion.div>
  );
};
```

---

## Responsive Design

### Breakpoints

```css
/* Tailwind default breakpoints */
--breakpoint-sm: 640px;   /* Mobile landscape */
--breakpoint-md: 768px;   /* Tablet portrait */
--breakpoint-lg: 1024px;  /* Tablet landscape / small desktop */
--breakpoint-xl: 1280px;  /* Desktop */
--breakpoint-2xl: 1536px; /* Large desktop */
```

### Layout Patterns

```tsx
// Responsive container
const Container = ({ children }) => (
  <div className="mx-auto px-4 sm:px-6 lg:px-8 max-w-7xl">
    {children}
  </div>
);

// Responsive grid
const Grid = ({ children, cols = { default: 1, sm: 2, lg: 3 } }) => (
  <div className={`
    grid gap-4 md:gap-6
    grid-cols-${cols.default}
    sm:grid-cols-${cols.sm}
    lg:grid-cols-${cols.lg}
  `}>
    {children}
  </div>
);
```

### Road View Responsiveness

```tsx
// The road view scrolls vertically and should:
// - Fill the width on mobile
// - Center with max-width on desktop
// - Allow pan/zoom on touch devices

const ResponsiveRoad = ({ children }) => (
  <div className="
    relative overflow-auto
    min-h-screen
    touch-pan-y touch-pinch-zoom
    lg:flex lg:justify-center
  ">
    <div className="
      w-full max-w-4xl
      mx-auto
    ">
      {children}
    </div>
  </div>
);
```

---

## Accessibility

### Focus States

```css
/* Custom focus ring for glassmorphism context */
.focus-ring {
  outline: none;
}

.focus-ring:focus-visible {
  outline: 2px solid var(--color-primary-400);
  outline-offset: 2px;
  box-shadow: 0 0 0 4px rgba(99, 102, 241, 0.2);
}
```

### Color Contrast

All text must meet WCAG AA standards:
- Large text (24px+): 3:1 minimum
- Normal text: 4.5:1 minimum

| Text Color | Background | Ratio | Pass |
|------------|------------|-------|------|
| `#ffffff` | `#1e1b4b` | 14.2:1 | Yes |
| `#94a3b8` | `#1e1b4b` | 5.6:1 | Yes |
| `#6366f1` | `#0f0c29` | 5.4:1 | Yes |
| `#fbbf24` | `#312e81` | 7.8:1 | Yes |

### Screen Reader Support

```tsx
// Announce dynamic content changes
const useAnnounce = () => {
  const announce = (message: string) => {
    const announcement = document.createElement('div');
    announcement.setAttribute('role', 'status');
    announcement.setAttribute('aria-live', 'polite');
    announcement.className = 'sr-only';
    announcement.textContent = message;
    document.body.appendChild(announcement);
    setTimeout(() => announcement.remove(), 1000);
  };

  return announce;
};

// Usage
const LessonComplete = () => {
  const announce = useAnnounce();

  useEffect(() => {
    announce('Lesson completed! You earned 3 stars.');
  }, []);

  return <StarAnimation />;
};
```

### ARIA Labels

```tsx
// Progress road accessibility
<svg role="img" aria-label="Learning progress road showing 45% completion">
  <title>Learning Progress</title>
  <desc>
    A winding road visualization showing your progress through the Bengali
    language course. You have completed 12 of 27 lessons.
  </desc>

  {/* Lesson nodes with proper labels */}
  <g role="listitem" aria-label="Lesson 5: Greetings - Completed with 4 stars">
    <LessonNode />
  </g>
</svg>
```

---

## Code Examples

### Complete Glass Card Component

```tsx
import { motion } from 'framer-motion';
import { cn } from '@/lib/utils';

interface GlassCardProps {
  children: React.ReactNode;
  className?: string;
  elevated?: boolean;
  tint?: 'none' | 'primary' | 'success' | 'warning';
  interactive?: boolean;
  onClick?: () => void;
}

export const GlassCard = ({
  children,
  className,
  elevated = false,
  tint = 'none',
  interactive = false,
  onClick,
}: GlassCardProps) => {
  const baseClasses = cn(
    // Base glass effect
    'backdrop-blur-xl border rounded-2xl',

    // Background based on elevation and tint
    elevated
      ? 'bg-white/[0.08] border-white/[0.15] shadow-xl shadow-black/20'
      : 'bg-white/[0.05] border-white/[0.1]',

    // Tint variations
    tint === 'primary' && 'bg-gradient-to-br from-primary-500/10 to-primary-500/5 border-primary-400/20',
    tint === 'success' && 'bg-gradient-to-br from-success/10 to-success/5 border-success/20',
    tint === 'warning' && 'bg-gradient-to-br from-warning/10 to-warning/5 border-warning/20',

    // Interactive states
    interactive && 'cursor-pointer transition-all duration-200 hover:bg-white/[0.1] hover:border-white/[0.2] hover:-translate-y-0.5',

    className
  );

  const Component = interactive ? motion.button : motion.div;

  return (
    <Component
      className={baseClasses}
      onClick={onClick}
      whileHover={interactive ? { scale: 1.02 } : undefined}
      whileTap={interactive ? { scale: 0.98 } : undefined}
    >
      {children}
    </Component>
  );
};
```

### Tailwind Configuration

```js
// tailwind.config.js
import defaultTheme from 'tailwindcss/defaultTheme';

export default {
  content: ['./index.html', './src/**/*.{js,ts,jsx,tsx}'],
  theme: {
    extend: {
      colors: {
        primary: {
          50: '#eef2ff',
          100: '#e0e7ff',
          200: '#c7d2fe',
          300: '#a5b4fc',
          400: '#818cf8',
          500: '#6366f1',
          600: '#4f46e5',
          700: '#4338ca',
          800: '#3730a3',
          900: '#312e81',
        },
        secondary: {
          50: '#fff7ed',
          100: '#ffedd5',
          200: '#fed7aa',
          300: '#fdba74',
          400: '#fb923c',
          500: '#f97316',
          600: '#ea580c',
          700: '#c2410c',
          800: '#9a3412',
          900: '#7c2d12',
        },
        mastery: {
          1: '#94a3b8',
          2: '#a78bfa',
          3: '#60a5fa',
          4: '#34d399',
          5: '#fbbf24',
        },
      },
      fontFamily: {
        sans: ['Inter', ...defaultTheme.fontFamily.sans],
        display: ['Lexend', ...defaultTheme.fontFamily.sans],
        mono: ['JetBrains Mono', ...defaultTheme.fontFamily.mono],
      },
      fontSize: {
        'display-xl': ['4rem', { lineHeight: '1.1', fontWeight: '700' }],
        'display-lg': ['3rem', { lineHeight: '1.2', fontWeight: '700' }],
        'display-md': ['2.25rem', { lineHeight: '1.2', fontWeight: '600' }],
        'heading-lg': ['1.875rem', { lineHeight: '1.3', fontWeight: '600' }],
        'heading-md': ['1.5rem', { lineHeight: '1.4', fontWeight: '600' }],
        'heading-sm': ['1.25rem', { lineHeight: '1.4', fontWeight: '500' }],
      },
      backdropBlur: {
        xs: '2px',
      },
      animation: {
        'star-spin': 'star-spin 0.6s ease-out',
        'fade-in-up': 'fade-in-up 0.3s ease-out',
        'pulse-glow': 'pulse-glow 2s ease-in-out infinite',
      },
      keyframes: {
        'star-spin': {
          '0%': { transform: 'scale(0) rotate(-180deg)' },
          '100%': { transform: 'scale(1) rotate(0deg)' },
        },
        'fade-in-up': {
          '0%': { opacity: '0', transform: 'translateY(10px)' },
          '100%': { opacity: '1', transform: 'translateY(0)' },
        },
        'pulse-glow': {
          '0%, 100%': { boxShadow: '0 0 20px rgba(99, 102, 241, 0.3)' },
          '50%': { boxShadow: '0 0 40px rgba(99, 102, 241, 0.6)' },
        },
      },
    },
  },
  plugins: [],
};
```

---

## Quick Reference

### Glass Classes

| Class | Use Case |
|-------|----------|
| `.glass` | Default glass panel |
| `.glass-elevated` | Prominent cards, modals |
| `.glass-subtle` | Nested elements |
| `.glass-interactive` | Buttons, clickable cards |
| `.glass-primary` | Primary-tinted panels |
| `.glass-success` | Success states |

### SVG Components

| Component | File | Props |
|-----------|------|-------|
| `RoadSegmentSVG` | `road-segments.tsx` | `type`, `position` |
| `LessonNodeSVG` | `lesson-node.tsx` | `status`, `lessonType`, `masteryStars` |
| `MasteryStarsSVG` | `stars.tsx` | `count`, `size` |
| `LockIcon` | `icons.tsx` | `size` |

### Animation Variants

| Variant | Use Case |
|---------|----------|
| `fadeInUp` | Page/section transitions |
| `scaleIn` | Modal/popover appearance |
| `staggerContainer` | List item animations |
| `starCollect` | Reward animations |
| `roadReveal` | Initial road reveal |
