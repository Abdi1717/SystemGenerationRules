# UI/UX Design Rules for AI Systems

## 🎯 Core Design Philosophy

**Design with tactics, not talent. Create interfaces that are intuitive, accessible, and delightful through systematic application of proven design principles.**

---

## 📋 Rule Categories

### 1. [Starting from Scratch Rules](#starting-from-scratch-rules)
### 2. [Layout & Hierarchy Rules](#layout--hierarchy-rules)
### 3. [Typography & Content Rules](#typography--content-rules)
### 4. [Color & Visual Design Rules](#color--visual-design-rules)
### 5. [Spacing & Component Rules](#spacing--component-rules)
### 6. [Depth & Visual Effects Rules](#depth--visual-effects-rules)
### 7. [Image & Media Rules](#image--media-rules)
### 8. [Interactive Elements Rules](#interactive-elements-rules)
### 9. [Accessibility & Usability Rules](#accessibility--usability-rules)
### 10. [Responsive Design Rules](#responsive-design-rules)
### 11. [Finishing Touches Rules](#finishing-touches-rules)
### 12. [Performance & Polish Rules](#performance--polish-rules)
### 13. [Edge Cases & User Consultation Rules](#edge-cases--user-consultation-rules)

---

## Starting from Scratch Rules

### Rule SS-01: Feature-First Design
**MUST**: Start with a feature, not a layout

```tsx
// ❌ AVOID: Starting with layout containers
const BadApproach = () => (
  <div className="grid grid-cols-3 gap-4">
    <div className="sidebar">
      {/* What goes here? */}
    </div>
    <div className="main-content">
      {/* What goes here? */}
    </div>
    <div className="right-panel">
      {/* What goes here? */}
    </div>
  </div>
)

// ✅ PREFER: Starting with core feature
const GoodApproach = () => {
  const [selectedProject, setSelectedProject] = useState(null)
  
  return (
    <ProjectViewer 
      project={selectedProject}
      onEdit={handleEdit}
      onShare={handleShare}
    />
  )
}

// Then build layout around the feature
const ProjectDashboard = () => (
  <div className="min-h-screen bg-gray-50">
    <ProjectList 
      projects={projects}
      onSelect={setSelectedProject}
      className="w-80 fixed left-0 top-0 h-full"
    />
    <main className="ml-80 p-8">
      <ProjectViewer project={selectedProject} />
    </main>
  </div>
)
```

**Design Process:**
1. Identify the core user action or need
2. Design the component that serves that need
3. Build supporting elements around it
4. Add layout containers last

### Rule SS-02: Limit Design Choices
**MUST**: Establish constraints to avoid decision paralysis

```css
/* ✅ GOOD: Limited, systematic choices */
:root {
  /* Typography Scale (4 sizes only) */
  --text-sm: 0.875rem;
  --text-base: 1rem;
  --text-lg: 1.25rem;
  --text-xl: 1.5rem;
  
  /* Spacing Scale (6 values only) */
  --space-xs: 0.5rem;
  --space-sm: 1rem;
  --space-md: 1.5rem;
  --space-lg: 2rem;
  --space-xl: 3rem;
  --space-2xl: 4rem;
  
  /* Color Palette (3 variations per color) */
  --blue-light: #dbeafe;
  --blue-base: #3b82f6;
  --blue-dark: #1d4ed8;
  
  --gray-light: #f3f4f6;
  --gray-base: #6b7280;
  --gray-dark: #374151;
}

/* ❌ AVOID: Too many arbitrary choices */
.bad-spacing {
  margin: 13px; /* Why 13? */
  padding: 17px 23px; /* Why these numbers? */
}
```

### Rule SS-03: Choose Design Personality
**MUST**: Establish consistent personality before starting

```tsx
// Define design personality with concrete choices
const DesignPersonality = {
  // Playful vs Professional
  tone: 'professional', // affects: colors, fonts, spacing
  
  // Rounded vs Sharp
  corners: 'rounded', // affects: border-radius values
  
  // Minimal vs Rich
  decoration: 'minimal', // affects: shadows, gradients, effects
  
  // Calm vs Energetic  
  energy: 'calm' // affects: animation speed, color saturation
}

// Apply personality consistently
const buttonStyles = {
  professional: {
    rounded: "rounded-md bg-blue-600 text-white font-medium",
    sharp: "bg-blue-600 text-white font-medium"
  },
  playful: {
    rounded: "rounded-full bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold",
    sharp: "bg-gradient-to-r from-purple-500 to-pink-500 text-white font-bold"
  }
}

const Button = ({ children, ...props }) => (
  <button 
    className={`
      px-6 py-2 transition-all duration-200
      ${buttonStyles[DesignPersonality.tone][DesignPersonality.corners]}
    `}
    {...props}
  >
    {children}
  </button>
)
```

### Rule SS-04: Don't Over-Design Initially
**MUST**: Start simple, add complexity only when needed

```tsx
// ✅ GOOD: Start with minimal viable design
const SimpleUserCard = ({ user }) => (
  <div className="bg-white p-6 rounded-lg border">
    <h3 className="font-semibold text-gray-900">{user.name}</h3>
    <p className="text-gray-600">{user.email}</p>
    <button className="mt-4 px-4 py-2 bg-blue-600 text-white rounded">
      View Profile
    </button>
  </div>
)

// ❌ AVOID: Over-designed first version
const OverDesignedUserCard = ({ user }) => (
  <div className="bg-gradient-to-br from-white to-gray-50 p-6 rounded-xl shadow-lg border border-gray-200 hover:shadow-xl transition-all duration-300 transform hover:-translate-y-1">
    <div className="flex items-center justify-between mb-4">
      <div className="flex items-center space-x-3">
        <div className="w-12 h-12 bg-gradient-to-br from-blue-400 to-purple-500 rounded-full flex items-center justify-center text-white font-bold text-lg">
          {user.name.charAt(0)}
        </div>
        <div>
          <h3 className="font-bold text-gray-900 text-lg">{user.name}</h3>
          <p className="text-gray-500 text-sm">{user.role}</p>
        </div>
      </div>
      <div className="flex space-x-2">
        <div className="w-3 h-3 bg-green-400 rounded-full animate-pulse"></div>
        <span className="text-green-600 text-xs font-medium">Online</span>
      </div>
    </div>
    <p className="text-gray-600 mb-4">{user.email}</p>
    <div className="flex space-x-2">
      <button className="flex-1 px-4 py-2 bg-gradient-to-r from-blue-500 to-blue-600 text-white rounded-lg hover:from-blue-600 hover:to-blue-700 transition-all duration-200 font-medium shadow-md">
        View Profile
      </button>
      <button className="px-4 py-2 border border-gray-300 text-gray-700 rounded-lg hover:bg-gray-50 transition-all duration-200">
        Message
      </button>
    </div>
  </div>
)

// Better: Start simple, then iterate based on needs
```

---

## Layout & Hierarchy Rules

### Rule LH-01: Visual Hierarchy Fundamentals
**MUST**: Establish clear visual hierarchy through size, weight, and contrast

```css
/* ✅ GOOD: Clear hierarchy */
.page-title {
  font-size: 2.5rem;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 1.5rem;
}

.section-title {
  font-size: 1.875rem;
  font-weight: 600;
  color: #2d2d2d;
  margin-bottom: 1rem;
}

.subsection-title {
  font-size: 1.25rem;
  font-weight: 500;
  color: #4a4a4a;
  margin-bottom: 0.75rem;
}

.body-text {
  font-size: 1rem;
  font-weight: 400;
  color: #666666;
  line-height: 1.6;
}
```

**Design Principles:**
- **Size**: Larger elements appear more important
- **Weight**: Bolder text draws attention first
- **Color**: Higher contrast creates stronger hierarchy
- **Spacing**: More space around elements increases perceived importance

### Rule LH-02: Information Density Management
**MUST**: Avoid cramming too much information into limited space

```tsx
// ❌ AVOID: Overcrowded interface
const CrowdedDashboard = () => (
  <div className="p-2">
    <h1 className="text-sm">Dashboard</h1>
    <div className="grid grid-cols-6 gap-1">
      <StatsCard title="Users" value="1,234" />
      <StatsCard title="Sales" value="$45,678" />
      <StatsCard title="Orders" value="890" />
      <StatsCard title="Revenue" value="$123K" />
      <StatsCard title="Growth" value="+12%" />
      <StatsCard title="Conversion" value="3.4%" />
    </div>
    <ComplexChart data={data} />
    <DataTable rows={100} columns={15} />
  </div>
)

// ✅ PREFER: Spacious, focused layout
const CleanDashboard = () => (
  <div className="p-8 max-w-7xl mx-auto">
    <div className="mb-8">
      <h1 className="text-3xl font-bold text-gray-900 mb-2">Dashboard</h1>
      <p className="text-gray-600">Overview of your business metrics</p>
    </div>
    
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-6 mb-8">
      <MetricCard 
        title="Total Users" 
        value="1,234" 
        change="+12%" 
        trend="up" 
      />
      <MetricCard 
        title="Revenue" 
        value="$45,678" 
        change="+8%" 
        trend="up" 
      />
      <MetricCard 
        title="Orders" 
        value="890" 
        change="-2%" 
        trend="down" 
      />
      <MetricCard 
        title="Conversion Rate" 
        value="3.4%" 
        change="+0.8%" 
        trend="up" 
      />
    </div>
    
    <div className="bg-white rounded-lg shadow-sm p-6">
      <h2 className="text-xl font-semibold mb-4">Sales Overview</h2>
      <SalesChart data={chartData} />
    </div>
  </div>
)
```

### Rule LH-03: Content Prioritization Strategy
**MUST**: Prioritize content based on user goals and business objectives

```tsx
// Primary action should be most prominent
const PricingCard = ({ plan }: { plan: PricingPlan }) => (
  <div className="bg-white rounded-lg border p-6">
    {plan.popular && (
      <div className="bg-blue-600 text-white text-sm font-medium px-3 py-1 rounded-full inline-block mb-4">
        Most Popular
      </div>
    )}
    
    <h3 className="text-xl font-semibold mb-2">{plan.name}</h3>
    <div className="mb-4">
      <span className="text-3xl font-bold">${plan.price}</span>
      <span className="text-gray-600">/month</span>
    </div>
    
    <ul className="space-y-2 mb-6">
      {plan.features.map(feature => (
        <li key={feature} className="flex items-center text-sm text-gray-600">
          <CheckIcon className="w-4 h-4 text-green-500 mr-2" />
          {feature}
        </li>
      ))}
    </ul>
    
    <Button 
      variant={plan.popular ? "primary" : "secondary"}
      size="full"
      className={plan.popular ? "bg-blue-600 hover:bg-blue-700" : ""}
    >
      {plan.popular ? "Get Started" : "Choose Plan"}
    </Button>
  </div>
)
```

### Rule LH-04: White Space Utilization
**MUST**: Use generous white space to improve readability and focus

```css
/* ✅ GOOD: Generous spacing */
.content-section {
  padding: 3rem 2rem;
  margin-bottom: 4rem;
}

.article-content {
  max-width: 65ch; /* Optimal reading width */
  line-height: 1.7;
  margin: 0 auto;
}

.article-content p {
  margin-bottom: 1.5rem;
}

.article-content h2 {
  margin-top: 3rem;
  margin-bottom: 1.5rem;
}

/* ❌ AVOID: Cramped spacing */
.cramped-content {
  padding: 0.5rem;
  margin-bottom: 0.5rem;
  line-height: 1.2;
}
```

---

## Typography & Content Rules

### Rule TC-01: Typography Scale System
**MUST**: Establish a consistent, harmonious type scale

```css
/* Modular scale based on 1.25 ratio (Major Third) */
:root {
  --text-xs: 0.75rem;    /* 12px */
  --text-sm: 0.875rem;   /* 14px */
  --text-base: 1rem;     /* 16px */
  --text-lg: 1.25rem;    /* 20px */
  --text-xl: 1.5625rem;  /* 25px */
  --text-2xl: 1.953rem;  /* 31px */
  --text-3xl: 2.441rem;  /* 39px */
  --text-4xl: 3.052rem;  /* 49px */
  --text-5xl: 3.815rem;  /* 61px */
}

.text-scale-demo {
  font-size: var(--text-base);
}

.heading-1 { font-size: var(--text-4xl); font-weight: 700; }
.heading-2 { font-size: var(--text-3xl); font-weight: 600; }
.heading-3 { font-size: var(--text-2xl); font-weight: 600; }
.heading-4 { font-size: var(--text-xl); font-weight: 500; }
.body-large { font-size: var(--text-lg); font-weight: 400; }
.body-text { font-size: var(--text-base); font-weight: 400; }
.caption { font-size: var(--text-sm); font-weight: 400; }
.fine-print { font-size: var(--text-xs); font-weight: 400; }
```

### Rule TC-02: Readable Line Length & Height
**MUST**: Optimize text for comfortable reading

```css
/* Optimal reading experience */
.readable-content {
  max-width: 65ch; /* 45-75 characters per line is optimal */
  line-height: 1.6; /* 1.4-1.8 for body text */
  font-size: 1rem;
  color: #2d3748; /* High contrast but not pure black */
}

.heading-readable {
  line-height: 1.2; /* Tighter for headings */
  max-width: 45ch;
}

.code-readable {
  line-height: 1.5; /* Slightly tighter for code */
  font-family: 'Fira Code', 'Monaco', 'Cascadia Code', monospace;
}
```

### Rule TC-03: Font Weight & Emphasis Strategy
**MUST**: Use font weight strategically for hierarchy and emphasis

```tsx
const TextHierarchyExample = () => (
  <article className="prose max-w-none">
    <h1 className="text-4xl font-bold text-gray-900 mb-4">
      Main Article Title
    </h1>
    
    <p className="text-xl text-gray-700 font-medium mb-6">
      Lead paragraph with slightly heavier weight to establish importance
    </p>
    
    <h2 className="text-2xl font-semibold text-gray-900 mt-8 mb-4">
      Section Heading
    </h2>
    
    <p className="text-base text-gray-700 font-normal leading-relaxed mb-4">
      Regular body text with normal weight for comfortable reading.
      <strong className="font-semibold text-gray-900">Important phrases</strong> 
      use semibold, not bold, to maintain readability.
    </p>
    
    <blockquote className="border-l-4 border-blue-500 pl-6 my-6">
      <p className="text-lg text-gray-600 font-medium italic">
        "Quotes use medium weight and italic styling for distinction"
      </p>
    </blockquote>
    
    <p className="text-sm text-gray-600 font-normal">
      Secondary information uses smaller size and lighter color, 
      not lighter font weight.
    </p>
  </article>
)
```

### Rule TC-04: Content Clarity Principles
**MUST**: Write clear, scannable content with meaningful headings

```tsx
// ❌ AVOID: Vague, generic content
const PoorContent = () => (
  <div>
    <h2>Settings</h2>
    <p>Configure your preferences here.</p>
    <button>Save</button>
  </div>
)

// ✅ PREFER: Specific, actionable content
const ClearContent = () => (
  <div className="space-y-6">
    <div>
      <h2 className="text-2xl font-semibold text-gray-900 mb-2">
        Notification Preferences
      </h2>
      <p className="text-gray-600 mb-4">
        Choose how and when you want to receive notifications about your projects.
      </p>
    </div>
    
    <div className="space-y-4">
      <NotificationSetting
        title="Email Notifications"
        description="Receive updates about project changes and team activity"
        enabled={emailNotifications}
        onChange={setEmailNotifications}
      />
      
      <NotificationSetting
        title="Browser Notifications"
        description="Get instant alerts for mentions and urgent updates"
        enabled={browserNotifications}
        onChange={setBrowserNotifications}
      />
    </div>
    
    <Button 
      variant="primary" 
      size="medium"
      onClick={handleSave}
      className="bg-blue-600 hover:bg-blue-700"
    >
      Save Notification Settings
    </Button>
  </div>
)
```

---

## Color & Visual Design Rules

### Rule CV-01: Color System Foundation
**MUST**: Establish a systematic color palette with semantic meaning

```css
:root {
  /* Primary Brand Colors */
  --primary-50: #eff6ff;
  --primary-100: #dbeafe;
  --primary-200: #bfdbfe;
  --primary-300: #93c5fd;
  --primary-400: #60a5fa;
  --primary-500: #3b82f6;  /* Main brand color */
  --primary-600: #2563eb;
  --primary-700: #1d4ed8;
  --primary-800: #1e40af;
  --primary-900: #1e3a8a;

  /* Semantic Colors */
  --success-50: #f0fdf4;
  --success-500: #22c55e;
  --success-600: #16a34a;

  --warning-50: #fffbeb;
  --warning-500: #f59e0b;
  --warning-600: #d97706;

  --error-50: #fef2f2;
  --error-500: #ef4444;
  --error-600: #dc2626;

  /* Neutral Colors */
  --gray-50: #f9fafb;
  --gray-100: #f3f4f6;
  --gray-200: #e5e7eb;
  --gray-300: #d1d5db;
  --gray-400: #9ca3af;
  --gray-500: #6b7280;
  --gray-600: #4b5563;
  --gray-700: #374151;
  --gray-800: #1f2937;
  --gray-900: #111827;
}

/* Semantic Usage */
.btn-primary { background-color: var(--primary-600); }
.btn-primary:hover { background-color: var(--primary-700); }

.alert-success { 
  background-color: var(--success-50); 
  border-color: var(--success-500);
  color: var(--success-600);
}

.text-error { color: var(--error-600); }
```

### Rule CV-02: Color Accessibility Standards
**MUST**: Ensure sufficient color contrast for accessibility

```css
/* ✅ GOOD: High contrast combinations */
.accessible-text {
  color: #1f2937; /* Gray 800 */
  background-color: #ffffff; /* White */
  /* Contrast ratio: 15.8:1 (AAA compliant) */
}

.accessible-button {
  color: #ffffff;
  background-color: #1d4ed8; /* Primary 700 */
  /* Contrast ratio: 10.4:1 (AAA compliant) */
}

.accessible-link {
  color: #2563eb; /* Primary 600 */
  /* Against white: 6.2:1 (AA compliant) */
}

/* ❌ AVOID: Low contrast combinations */
.poor-contrast {
  color: #9ca3af; /* Gray 400 */
  background-color: #ffffff;
  /* Contrast ratio: 2.8:1 (Fails AA standard) */
}

/* Focus states must be highly visible */
.focus-visible {
  outline: 2px solid var(--primary-600);
  outline-offset: 2px;
}
```

### Rule CV-03: Color Meaning & Semantics
**MUST**: Use colors consistently to convey meaning

```tsx
const StatusIndicators = {
  success: "bg-green-100 text-green-800 border-green-200",
  warning: "bg-yellow-100 text-yellow-800 border-yellow-200", 
  error: "bg-red-100 text-red-800 border-red-200",
  info: "bg-blue-100 text-blue-800 border-blue-200",
  neutral: "bg-gray-100 text-gray-800 border-gray-200"
}

const Alert = ({ type, children }: { type: keyof typeof StatusIndicators, children: React.ReactNode }) => (
  <div className={`p-4 rounded-lg border ${StatusIndicators[type]}`}>
    <div className="flex items-center">
      {type === 'success' && <CheckCircleIcon className="w-5 h-5 mr-3" />}
      {type === 'warning' && <ExclamationTriangleIcon className="w-5 h-5 mr-3" />}
      {type === 'error' && <XCircleIcon className="w-5 h-5 mr-3" />}
      {type === 'info' && <InformationCircleIcon className="w-5 h-5 mr-3" />}
      <div>{children}</div>
    </div>
  </div>
)
```

### Rule CV-04: Visual Depth & Elevation
**MUST**: Use shadows and elevation to create hierarchy and depth

```css
/* Shadow system for elevation */
:root {
  --shadow-xs: 0 1px 2px 0 rgb(0 0 0 / 0.05);
  --shadow-sm: 0 1px 3px 0 rgb(0 0 0 / 0.1), 0 1px 2px -1px rgb(0 0 0 / 0.1);
  --shadow-md: 0 4px 6px -1px rgb(0 0 0 / 0.1), 0 2px 4px -2px rgb(0 0 0 / 0.1);
  --shadow-lg: 0 10px 15px -3px rgb(0 0 0 / 0.1), 0 4px 6px -4px rgb(0 0 0 / 0.1);
  --shadow-xl: 0 20px 25px -5px rgb(0 0 0 / 0.1), 0 8px 10px -6px rgb(0 0 0 / 0.1);
  --shadow-2xl: 0 25px 50px -12px rgb(0 0 0 / 0.25);
}

/* Elevation hierarchy */
.card { 
  box-shadow: var(--shadow-sm);
  transition: box-shadow 0.2s ease;
}

.card:hover { 
  box-shadow: var(--shadow-md); 
}

.modal { 
  box-shadow: var(--shadow-2xl); 
}

.floating-action-button { 
  box-shadow: var(--shadow-lg); 
}

.dropdown-menu { 
  box-shadow: var(--shadow-xl); 
}
```

---

## Depth & Visual Effects Rules

### Rule DVE-01: Natural Light Emulation
**MUST**: Use shadows that emulate natural light from above

```css
/* ✅ GOOD: Natural light shadows */
.card {
  /* Light source from top-left, slightly offset */
  box-shadow: 
    0 1px 3px rgba(0, 0, 0, 0.12),
    0 1px 2px rgba(0, 0, 0, 0.24);
}

.elevated-card {
  /* Higher elevation = longer shadow */
  box-shadow: 
    0 4px 6px rgba(0, 0, 0, 0.07),
    0 2px 4px rgba(0, 0, 0, 0.06);
}

.floating-element {
  /* Very high elevation */
  box-shadow: 
    0 10px 25px rgba(0, 0, 0, 0.15),
    0 5px 10px rgba(0, 0, 0, 0.05);
}

/* ❌ AVOID: Unnatural shadow directions */
.bad-shadow {
  box-shadow: 0 -5px 10px rgba(0, 0, 0, 0.3); /* Light from below */
  box-shadow: 5px 0 10px rgba(0, 0, 0, 0.3);  /* Light from right */
}
```

### Rule DVE-02: Elevation Hierarchy
**MUST**: Use consistent elevation levels to show interface layers

```tsx
const ElevationSystem = {
  surface: "shadow-none", // 0dp - Surface level
  raised: "shadow-sm",    // 2dp - Raised elements
  overlay: "shadow-md",   // 4dp - Cards, buttons
  sticky: "shadow-lg",    // 6dp - Sticky headers, FABs  
  modal: "shadow-xl",     // 8dp - Modals, drawers
  popover: "shadow-2xl"   // 12dp - Tooltips, dropdowns
}

const Card = ({ elevation = 'overlay', children }) => (
  <div className={`bg-white rounded-lg ${ElevationSystem[elevation]}`}>
    {children}
  </div>
)

// Usage example showing hierarchy
const Interface = () => (
  <div className="bg-gray-50 min-h-screen">
    {/* Base surface */}
    <nav className={`bg-white ${ElevationSystem.sticky} p-4`}>
      Navigation
    </nav>
    
    {/* Cards on surface */}
    <main className="p-6 space-y-6">
      <Card elevation="overlay">
        <div className="p-6">Main content card</div>
      </Card>
      
      <Card elevation="raised">
        <div className="p-4">Secondary content</div>
      </Card>
    </main>
    
    {/* Floating action button */}
    <button className={`fixed bottom-6 right-6 ${ElevationSystem.sticky} w-14 h-14 bg-blue-600 rounded-full`}>
      +
    </button>
  </div>
)
```

### Rule DVE-03: Layered Design Through Overlap
**MUST**: Create depth by overlapping elements strategically

```tsx
// ✅ GOOD: Strategic overlapping for depth
const HeroSection = () => (
  <div className="relative bg-gradient-to-br from-blue-600 to-blue-800 overflow-hidden">
    {/* Background pattern */}
    <div className="absolute inset-0 opacity-10">
      <svg className="w-full h-full" viewBox="0 0 100 100">
        <defs>
          <pattern id="grid" width="10" height="10" patternUnits="userSpaceOnUse">
            <path d="M 10 0 L 0 0 0 10" fill="none" stroke="white" strokeWidth="0.5"/>
          </pattern>
        </defs>
        <rect width="100" height="100" fill="url(#grid)" />
      </svg>
    </div>
    
    {/* Content layer */}
    <div className="relative z-10 px-6 py-20">
      <h1 className="text-4xl font-bold text-white mb-4">
        Welcome to Our Platform
      </h1>
      <p className="text-xl text-blue-100 mb-8 max-w-2xl">
        Build amazing products with our comprehensive design system
      </p>
      
      {/* Overlapping cards */}
      <div className="flex space-x-4">
        <div className="bg-white rounded-lg p-6 shadow-lg transform -rotate-2">
          <h3 className="font-semibold">Feature One</h3>
        </div>
        <div className="bg-white rounded-lg p-6 shadow-lg transform rotate-1 -ml-4">
          <h3 className="font-semibold">Feature Two</h3>
        </div>
        <div className="bg-white rounded-lg p-6 shadow-lg transform -rotate-1 -ml-4">
          <h3 className="font-semibold">Feature Three</h3>
        </div>
      </div>
    </div>
  </div>
)

// Profile card with overlapping avatar
const ProfileCard = ({ user }) => (
  <div className="bg-white rounded-xl shadow-lg overflow-hidden">
    {/* Cover image */}
    <div className="h-32 bg-gradient-to-r from-blue-400 to-purple-500"></div>
    
    {/* Content with overlapping avatar */}
    <div className="px-6 pb-6">
      <div className="flex items-end -mt-16 mb-4">
        <img 
          src={user.avatar}
          className="w-24 h-24 rounded-full border-4 border-white shadow-lg"
          alt={user.name}
        />
        <div className="ml-4 pb-2">
          <h2 className="text-xl font-bold text-gray-900">{user.name}</h2>
          <p className="text-gray-600">{user.role}</p>
        </div>
      </div>
      
      <p className="text-gray-700">{user.bio}</p>
    </div>
  </div>
)
```

### Rule DVE-04: Subtle Depth in Flat Design
**MUST**: Add depth even in minimalist interfaces

```css
/* Subtle depth techniques for flat design */
.subtle-depth-card {
  background: linear-gradient(145deg, #ffffff 0%, #f8f9fa 100%);
  border: 1px solid rgba(0, 0, 0, 0.05);
  border-bottom-color: rgba(0, 0, 0, 0.1);
}

.subtle-button {
  background: linear-gradient(145deg, #3b82f6 0%, #2563eb 100%);
  border-bottom: 2px solid #1d4ed8;
  transition: all 0.2s ease;
}

.subtle-button:hover {
  transform: translateY(-1px);
  border-bottom-width: 3px;
}

.subtle-button:active {
  transform: translateY(0);
  border-bottom-width: 1px;
}

/* Inset/embossed effects */
.inset-input {
  background: #f8f9fa;
  border: 1px solid #e9ecef;
  box-shadow: inset 0 1px 2px rgba(0, 0, 0, 0.05);
}

.embossed-text {
  color: #ffffff;
  text-shadow: 0 1px 2px rgba(0, 0, 0, 0.2);
}
```

---

## Image & Media Rules

### Rule IM-01: High-Quality Image Standards
**MUST**: Use high-quality, contextually appropriate images

```tsx
// Image quality and optimization
const OptimizedImage = ({ src, alt, className, ...props }) => (
  <picture className={className}>
    {/* WebP for modern browsers */}
    <source 
      srcSet={`${src}?format=webp&w=400 400w, ${src}?format=webp&w=800 800w`}
      type="image/webp" 
    />
    
    {/* Fallback for older browsers */}
    <img
      src={`${src}?w=400`}
      srcSet={`${src}?w=400 400w, ${src}?w=800 800w`}
      alt={alt}
      loading="lazy"
      className="w-full h-auto"
      {...props}
    />
  </picture>
)

// ✅ GOOD: Contextual image usage
const ProductCard = ({ product }) => (
  <div className="bg-white rounded-lg shadow-sm overflow-hidden">
    <OptimizedImage
      src={product.imageUrl}
      alt={`${product.name} - ${product.category}`}
      className="w-full h-48 object-cover"
    />
    <div className="p-4">
      <h3 className="font-semibold text-gray-900">{product.name}</h3>
      <p className="text-gray-600">{product.description}</p>
      <div className="mt-4 flex items-center justify-between">
        <span className="text-xl font-bold text-gray-900">${product.price}</span>
        <button className="px-4 py-2 bg-blue-600 text-white rounded hover:bg-blue-700">
          Add to Cart
        </button>
      </div>
    </div>
  </div>
)
```

### Rule IM-02: Text Contrast Over Images
**MUST**: Ensure readable text over images using overlays or other techniques

```css
/* Technique 1: Dark overlay */
.hero-with-overlay {
  position: relative;
  background-image: url('hero-image.jpg');
  background-size: cover;
  background-position: center;
}

.hero-with-overlay::before {
  content: '';
  position: absolute;
  inset: 0;
  background: rgba(0, 0, 0, 0.4); /* Adjust opacity as needed */
}

.hero-with-overlay .content {
  position: relative;
  z-index: 1;
  color: white;
}

/* Technique 2: Gradient overlay */
.hero-with-gradient {
  background: 
    linear-gradient(
      135deg, 
      rgba(59, 130, 246, 0.8) 0%, 
      rgba(37, 99, 235, 0.6) 100%
    ),
    url('hero-image.jpg');
  background-size: cover;
  background-position: center;
}

/* Technique 3: Text shadow for light overlays */
.light-text-shadow {
  color: white;
  text-shadow: 
    0 1px 2px rgba(0, 0, 0, 0.5),
    0 0 8px rgba(0, 0, 0, 0.3);
}

/* Technique 4: Background blur area */
.text-backdrop {
  backdrop-filter: blur(8px);
  background: rgba(255, 255, 255, 0.9);
  border-radius: 8px;
  padding: 1rem;
}
```

```tsx
// React component with text overlay
const ImageHero = ({ image, title, subtitle, cta }) => (
  <div className="relative h-96 flex items-center justify-center overflow-hidden rounded-xl">
    <img 
      src={image}
      alt=""
      className="absolute inset-0 w-full h-full object-cover"
    />
    
    {/* Dark overlay for contrast */}
    <div className="absolute inset-0 bg-black bg-opacity-40"></div>
    
    {/* Content */}
    <div className="relative z-10 text-center text-white max-w-2xl px-6">
      <h1 className="text-4xl font-bold mb-4 text-shadow-lg">
        {title}
      </h1>
      <p className="text-xl mb-8 text-shadow">
        {subtitle}
      </p>
      <button className="px-8 py-3 bg-white text-gray-900 font-semibold rounded-lg hover:bg-gray-100 transition-colors">
        {cta}
      </button>
    </div>
  </div>
)
```

### Rule IM-03: Respect Image Aspect Ratios
**MUST**: Maintain intended aspect ratios and prevent distortion

```tsx
// Aspect ratio containers
const AspectRatioBox = ({ ratio, children, className = '' }) => {
  const ratios = {
    '16:9': 'aspect-video',    // 16:9 ratio
    '4:3': 'aspect-4/3',       // 4:3 ratio
    '1:1': 'aspect-square',    // Square
    '3:2': 'aspect-3/2',       // 3:2 ratio
    '21:9': 'aspect-21/9'      // Ultra-wide
  }
  
  return (
    <div className={`${ratios[ratio]} ${className}`}>
      {children}
    </div>
  )
}

// Usage examples
const ImageGallery = ({ images }) => (
  <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
    {images.map(image => (
      <AspectRatioBox key={image.id} ratio="4:3" className="overflow-hidden rounded-lg">
        <img 
          src={image.url}
          alt={image.alt}
          className="w-full h-full object-cover hover:scale-105 transition-transform duration-300"
        />
      </AspectRatioBox>
    ))}
  </div>
)

// Video player with maintained aspect ratio
const VideoPlayer = ({ src, poster }) => (
  <AspectRatioBox ratio="16:9" className="bg-black rounded-lg overflow-hidden">
    <video 
      controls
      poster={poster}
      className="w-full h-full"
    >
      <source src={src} type="video/mp4" />
      Your browser does not support the video tag.
    </video>
  </AspectRatioBox>
)
```

### Rule IM-04: Handle User-Generated Content
**MUST**: Design defensively for unpredictable user content

```tsx
// Defensive image component
const UserAvatar = ({ 
  src, 
  name, 
  size = 'md',
  fallbackColor = 'bg-gray-500' 
}) => {
  const [imageError, setImageError] = useState(false)
  const [imageLoading, setImageLoading] = useState(true)
  
  const sizes = {
    sm: 'w-8 h-8 text-xs',
    md: 'w-12 h-12 text-sm', 
    lg: 'w-16 h-16 text-base',
    xl: 'w-24 h-24 text-xl'
  }
  
  const initials = name
    ?.split(' ')
    .map(n => n[0])
    .join('')
    .toUpperCase()
    .slice(0, 2) || '?'
  
  if (imageError || !src) {
    return (
      <div className={`
        ${sizes[size]} ${fallbackColor}
        rounded-full flex items-center justify-center
        text-white font-medium
      `}>
        {initials}
      </div>
    )
  }
  
  return (
    <div className={`${sizes[size]} rounded-full overflow-hidden bg-gray-200 relative`}>
      {imageLoading && (
        <div className="absolute inset-0 bg-gray-200 animate-pulse"></div>
      )}
      <img
        src={src}
        alt={name}
        className="w-full h-full object-cover"
        onError={() => setImageError(true)}
        onLoad={() => setImageLoading(false)}
      />
    </div>
  )
}

// User-generated content card with defensive design
const UserPost = ({ post }) => (
  <div className="bg-white rounded-lg border p-4 space-y-4">
    <div className="flex items-center space-x-3">
      <UserAvatar src={post.author.avatar} name={post.author.name} />
      <div>
        <h4 className="font-semibold text-gray-900 truncate max-w-xs">
          {post.author.name}
        </h4>
        <p className="text-sm text-gray-500">{formatTimeAgo(post.createdAt)}</p>
      </div>
    </div>
    
    {/* Truncate long content */}
    <div className="prose prose-sm max-w-none">
      <p className="line-clamp-3">
        {post.content}
      </p>
    </div>
    
    {/* Handle optional images */}
    {post.images && post.images.length > 0 && (
      <div className="grid grid-cols-2 gap-2 max-h-64 overflow-hidden rounded-lg">
        {post.images.slice(0, 4).map((image, index) => (
          <AspectRatioBox key={index} ratio="1:1">
            <img
              src={image.url}
              alt={image.alt || `Image ${index + 1}`}
              className="w-full h-full object-cover"
              onError={(e) => {
                e.target.style.display = 'none'
              }}
            />
          </AspectRatioBox>
        ))}
      </div>
    )}
  </div>
)
```

---

## Spacing & Component Rules

### Rule SC-01: Systematic Spacing Scale
**MUST**: Use a consistent spacing system based on a base unit

```css
/* 8px base unit spacing system */
:root {
  --space-0: 0;
  --space-1: 0.25rem;  /* 4px */
  --space-2: 0.5rem;   /* 8px */
  --space-3: 0.75rem;  /* 12px */
  --space-4: 1rem;     /* 16px */
  --space-5: 1.25rem;  /* 20px */
  --space-6: 1.5rem;   /* 24px */
  --space-8: 2rem;     /* 32px */
  --space-10: 2.5rem;  /* 40px */
  --space-12: 3rem;    /* 48px */
  --space-16: 4rem;    /* 64px */
  --space-20: 5rem;    /* 80px */
  --space-24: 6rem;    /* 96px */
  --space-32: 8rem;    /* 128px */
}

/* Component spacing examples */
.button {
  padding: var(--space-3) var(--space-6); /* 12px 24px */
}

.card {
  padding: var(--space-6); /* 24px */
  margin-bottom: var(--space-6);
}

.section {
  margin-bottom: var(--space-16); /* 64px */
}

.page-content {
  padding: var(--space-8) var(--space-6); /* 32px 24px */
}
```

### Rule SC-02: Component Sizing Consistency
**MUST**: Establish consistent sizing for interactive elements

```tsx
// Size variants for buttons
const buttonSizes = {
  xs: "px-2 py-1 text-xs",
  sm: "px-3 py-1.5 text-sm", 
  md: "px-4 py-2 text-base",
  lg: "px-6 py-3 text-lg",
  xl: "px-8 py-4 text-xl"
}

// Size variants for form inputs
const inputSizes = {
  sm: "px-3 py-1.5 text-sm h-8",
  md: "px-4 py-2 text-base h-10",
  lg: "px-4 py-3 text-lg h-12"
}

// Consistent touch targets (minimum 44px for mobile)
const touchTargets = {
  minimum: "min-h-[44px] min-w-[44px]",
  comfortable: "min-h-[48px] min-w-[48px]"
}

const Button = ({ size = 'md', children, ...props }: ButtonProps) => (
  <button 
    className={`
      inline-flex items-center justify-center
      font-medium rounded-md
      transition-colors duration-200
      ${buttonSizes[size]}
      ${touchTargets.comfortable}
      focus:outline-none focus:ring-2 focus:ring-offset-2
    `}
    {...props}
  >
    {children}
  </button>
)
```

### Rule SC-03: Grid & Layout Consistency
**MUST**: Use consistent grid systems and layout patterns

```css
/* CSS Grid layout system */
.grid-container {
  display: grid;
  gap: var(--space-6);
  grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
}

/* Flexbox utilities */
.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.flex-between {
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.flex-column {
  display: flex;
  flex-direction: column;
  gap: var(--space-4);
}

/* Container max-widths */
.container-sm { max-width: 640px; }
.container-md { max-width: 768px; }
.container-lg { max-width: 1024px; }
.container-xl { max-width: 1280px; }
.container-2xl { max-width: 1536px; }

.container {
  margin: 0 auto;
  padding: 0 var(--space-6);
}
```

### Rule SC-04: Component Grouping & Alignment
**MUST**: Group related elements and align them properly

```tsx
// ✅ GOOD: Proper grouping and alignment
const UserProfile = ({ user }: { user: User }) => (
  <div className="bg-white rounded-lg shadow-sm border p-6">
    {/* Header section */}
    <div className="flex items-center space-x-4 mb-6">
      <img 
        src={user.avatar} 
        alt={user.name}
        className="w-16 h-16 rounded-full object-cover"
      />
      <div>
        <h2 className="text-xl font-semibold text-gray-900">{user.name}</h2>
        <p className="text-gray-600">{user.email}</p>
      </div>
    </div>
    
    {/* Stats section */}
    <div className="grid grid-cols-3 gap-4 mb-6">
      <StatItem label="Projects" value={user.projectCount} />
      <StatItem label="Team Members" value={user.teamSize} />
      <StatItem label="Since" value={formatDate(user.joinDate)} />
    </div>
    
    {/* Actions section */}
    <div className="flex justify-end space-x-3">
      <Button variant="secondary" size="sm">Edit Profile</Button>
      <Button variant="primary" size="sm">View Projects</Button>
    </div>
  </div>
)

// ❌ AVOID: Poor grouping and alignment
const PoorUserProfile = ({ user }: { user: User }) => (
  <div className="p-2">
    <img src={user.avatar} className="w-12 h-12" />
    <h2>{user.name}</h2>
    <button>Edit</button>
    <p>{user.email}</p>
    <span>Projects: {user.projectCount}</span>
    <button>View Projects</button>
    <div>Since: {user.joinDate}</div>
  </div>
)
```

---

## Interactive Elements Rules

### Rule IE-01: Button States & Feedback
**MUST**: Provide clear visual feedback for all interactive states

```css
.button {
  /* Base state */
  background-color: var(--primary-600);
  color: white;
  border: none;
  padding: 0.75rem 1.5rem;
  border-radius: 0.5rem;
  font-weight: 500;
  cursor: pointer;
  transition: all 0.2s ease;
  
  /* Hover state */
  &:hover {
    background-color: var(--primary-700);
    transform: translateY(-1px);
    box-shadow: var(--shadow-md);
  }
  
  /* Active state */
  &:active {
    transform: translateY(0);
    box-shadow: var(--shadow-sm);
  }
  
  /* Focus state */
  &:focus-visible {
    outline: 2px solid var(--primary-600);
    outline-offset: 2px;
  }
  
  /* Disabled state */
  &:disabled {
    background-color: var(--gray-300);
    color: var(--gray-500);
    cursor: not-allowed;
    transform: none;
    box-shadow: none;
  }
  
  /* Loading state */
  &[aria-busy="true"] {
    position: relative;
    color: transparent;
    
    &::after {
      content: "";
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      width: 1rem;
      height: 1rem;
      border: 2px solid transparent;
      border-top: 2px solid currentColor;
      border-radius: 50%;
      animation: spin 1s linear infinite;
    }
  }
}

@keyframes spin {
  to { transform: translate(-50%, -50%) rotate(360deg); }
}
```

### Rule IE-02: Form Design & Validation
**MUST**: Create intuitive, accessible forms with clear validation

```tsx
const FormField = ({ 
  label, 
  error, 
  required, 
  children,
  helpText 
}: FormFieldProps) => (
  <div className="space-y-2">
    <label className="block text-sm font-medium text-gray-700">
      {label}
      {required && <span className="text-red-500 ml-1">*</span>}
    </label>
    
    <div className="relative">
      {children}
      {error && (
        <div className="absolute inset-y-0 right-0 pr-3 flex items-center pointer-events-none">
          <ExclamationCircleIcon className="h-5 w-5 text-red-500" />
        </div>
      )}
    </div>
    
    {helpText && !error && (
      <p className="text-sm text-gray-500">{helpText}</p>
    )}
    
    {error && (
      <p className="text-sm text-red-600" role="alert">{error}</p>
    )}
  </div>
)

const Input = ({ error, ...props }: InputProps) => (
  <input
    className={`
      block w-full px-3 py-2 border rounded-md
      placeholder-gray-400 text-gray-900
      focus:outline-none focus:ring-2 focus:ring-offset-2
      transition-colors duration-200
      ${error 
        ? 'border-red-300 focus:border-red-500 focus:ring-red-500' 
        : 'border-gray-300 focus:border-primary-500 focus:ring-primary-500'
      }
    `}
    aria-invalid={error ? 'true' : 'false'}
    {...props}
  />
)

// Usage example
const ContactForm = () => (
  <form className="space-y-6 max-w-md">
    <FormField 
      label="Email Address" 
      required
      error={errors.email}
      helpText="We'll never share your email with anyone else."
    >
      <Input 
        type="email"
        placeholder="john@example.com"
        error={errors.email}
        {...register('email')}
      />
    </FormField>
    
    <FormField 
      label="Message" 
      required
      error={errors.message}
    >
      <textarea 
        className="block w-full px-3 py-2 border border-gray-300 rounded-md"
        rows={4}
        placeholder="Your message..."
        {...register('message')}
      />
    </FormField>
    
    <Button type="submit" className="w-full">
      Send Message
    </Button>
  </form>
)
```

---

## Accessibility & Usability Rules

### Rule AU-01: Keyboard Navigation
**MUST**: Ensure all interactive elements are keyboard accessible

```tsx
// Focus management for modals
const Modal = ({ isOpen, onClose, children }: ModalProps) => {
  const modalRef = useRef<HTMLDivElement>(null)
  
  useEffect(() => {
    if (isOpen) {
      // Focus first focusable element in modal
      const firstFocusable = modalRef.current?.querySelector(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      ) as HTMLElement
      firstFocusable?.focus()
    }
  }, [isOpen])
  
  const handleKeyDown = (e: React.KeyboardEvent) => {
    if (e.key === 'Escape') {
      onClose()
    }
    
    // Trap focus within modal
    if (e.key === 'Tab') {
      const focusableElements = modalRef.current?.querySelectorAll(
        'button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])'
      )
      if (focusableElements) {
        const first = focusableElements[0] as HTMLElement
        const last = focusableElements[focusableElements.length - 1] as HTMLElement
        
        if (e.shiftKey && document.activeElement === first) {
          e.preventDefault()
          last.focus()
        } else if (!e.shiftKey && document.activeElement === last) {
          e.preventDefault()
          first.focus()
        }
      }
    }
  }
  
  if (!isOpen) return null
  
  return (
    <div 
      className="fixed inset-0 z-50 flex items-center justify-center bg-black bg-opacity-50"
      onClick={onClose}
    >
      <div
        ref={modalRef}
        className="bg-white rounded-lg p-6 max-w-md w-full mx-4"
        onClick={e => e.stopPropagation()}
        onKeyDown={handleKeyDown}
        role="dialog"
        aria-modal="true"
      >
        {children}
      </div>
    </div>
  )
}
```

### Rule AU-02: Screen Reader Support
**MUST**: Provide proper ARIA labels and semantic markup

```tsx
// Accessible data table
const DataTable = ({ data, columns }: DataTableProps) => (
  <div className="overflow-x-auto">
    <table className="min-w-full bg-white border" role="table">
      <thead className="bg-gray-50">
        <tr>
          {columns.map(column => (
            <th
              key={column.key}
              scope="col"
              className="px-6 py-3 text-left text-xs font-medium text-gray-500 uppercase tracking-wider"
            >
              {column.label}
            </th>
          ))}
        </tr>
      </thead>
      <tbody className="divide-y divide-gray-200">
        {data.map((row, index) => (
          <tr key={index} className={index % 2 === 0 ? 'bg-white' : 'bg-gray-50'}>
            {columns.map(column => (
              <td
                key={column.key}
                className="px-6 py-4 whitespace-nowrap text-sm text-gray-900"
              >
                {row[column.key]}
              </td>
            ))}
          </tr>
        ))}
      </tbody>
    </table>
  </div>
)
```

### Rule AU-03: Color Independence
**MUST**: Never rely solely on color to convey information

```tsx
// ✅ GOOD: Multiple visual cues
const StatusBadge = ({ status }: { status: 'active' | 'inactive' | 'pending' }) => {
  const statusConfig = {
    active: {
      color: 'bg-green-100 text-green-800',
      icon: CheckCircleIcon,
      label: 'Active'
    },
    inactive: {
      color: 'bg-red-100 text-red-800', 
      icon: XCircleIcon,
      label: 'Inactive'
    },
    pending: {
      color: 'bg-yellow-100 text-yellow-800',
      icon: ClockIcon,
      label: 'Pending'
    }
  }
  
  const config = statusConfig[status]
  const Icon = config.icon
  
  return (
    <span className={`inline-flex items-center px-2.5 py-0.5 rounded-full text-xs font-medium ${config.color}`}>
      <Icon className="w-3 h-3 mr-1" />
      {config.label}
    </span>
  )
}
```

---

## Responsive Design Rules

### Rule RD-01: Mobile-First Approach
**MUST**: Design for mobile devices first, then enhance for larger screens

```css
/* Mobile-first responsive design */
.container {
  padding: 1rem;
  max-width: 100%;
}

/* Tablet styles */
@media (min-width: 768px) {
  .container {
    padding: 1.5rem;
    max-width: 768px;
    margin: 0 auto;
  }
}

/* Desktop styles */
@media (min-width: 1024px) {
  .container {
    padding: 2rem;
    max-width: 1024px;
  }
}

/* Large desktop styles */
@media (min-width: 1280px) {
  .container {
    max-width: 1280px;
  }
}
```

### Rule RD-02: Touch-Friendly Interfaces
**MUST**: Ensure interactive elements are appropriately sized for touch

```css
/* Minimum touch target sizes */
.touch-target {
  min-height: 44px;
  min-width: 44px;
  display: inline-flex;
  align-items: center;
  justify-content: center;
}

/* Comfortable spacing between touch targets */
.touch-list {
  display: flex;
  flex-direction: column;
  gap: 8px;
}

.touch-list-horizontal {
  display: flex;
  gap: 12px;
}

/* Mobile-optimized button sizing */
.mobile-button {
  padding: 12px 24px;
  font-size: 16px; /* Prevents zoom on iOS */
  border-radius: 8px;
}

/* Form elements for mobile */
.mobile-input {
  font-size: 16px; /* Prevents zoom on iOS */
  padding: 12px 16px;
  border-radius: 8px;
  min-height: 44px;
}
```

---

## Performance & Polish Rules

### Rule PP-01: Perceived Performance
**MUST**: Optimize for perceived performance with loading states and animations

```tsx
// Skeleton loading for better perceived performance
const CardSkeleton = () => (
  <div className="animate-pulse">
    <div className="bg-gray-200 h-48 w-full rounded-t-lg"></div>
    <div className="p-4 space-y-3">
      <div className="bg-gray-200 h-4 w-3/4 rounded"></div>
      <div className="bg-gray-200 h-4 w-1/2 rounded"></div>
      <div className="bg-gray-200 h-4 w-full rounded"></div>
    </div>
  </div>
)
```

### Rule PP-02: Micro-interactions & Feedback
**MUST**: Provide subtle feedback for user actions

```css
/* Smooth transitions for interactive elements */
.interactive {
  transition: all 0.2s ease;
}

.interactive:hover {
  transform: translateY(-1px);
}

.interactive:active {
  transform: translateY(0);
}

/* Button press feedback */
.button-press {
  transition: transform 0.1s ease;
}

.button-press:active {
  transform: scale(0.98);
}
```

### Rule PP-03: Consistency & Cohesion
**MUST**: Maintain visual and behavioral consistency throughout the application

```tsx
// Design system components with consistent API
const Button = ({ 
  variant = 'primary', 
  size = 'md', 
  children, 
  loading = false,
  ...props 
}: ButtonProps) => {
  const baseClasses = "inline-flex items-center justify-center font-medium rounded-md transition-colors duration-200 focus:outline-none focus:ring-2 focus:ring-offset-2"
  
  const variants = {
    primary: "bg-blue-600 hover:bg-blue-700 text-white focus:ring-blue-500",
    secondary: "bg-gray-200 hover:bg-gray-300 text-gray-900 focus:ring-gray-500",
    danger: "bg-red-600 hover:bg-red-700 text-white focus:ring-red-500",
    ghost: "hover:bg-gray-100 text-gray-700 focus:ring-gray-500"
  }
  
  const sizes = {
    sm: "px-3 py-1.5 text-sm",
    md: "px-4 py-2 text-base",
    lg: "px-6 py-3 text-lg"
  }
  
  return (
    <button
      className={`${baseClasses} ${variants[variant]} ${sizes[size]}`}
      disabled={loading}
      {...props}
    >
      {loading ? (
        <LoadingSpinner className="w-4 h-4 mr-2" />
      ) : null}
      {children}
    </button>
  )
}
```

---

## Implementation Process for AI Systems

### Step 1: Analysis Phase
1. **Understand User Context**: Who are the users and what are their goals?
2. **Identify Content Priority**: What information is most important?
3. **Determine Device Context**: What devices will be used?
4. **Assess Technical Constraints**: What are the performance requirements?

### Step 2: Design Foundation
1. **Establish Color Palette**: Create semantic color system
2. **Define Typography Scale**: Set up consistent type hierarchy
3. **Create Spacing System**: Establish rhythm and consistency
4. **Plan Component Architecture**: Design reusable components

### Step 3: Implementation
1. **Start Mobile-First**: Design for smallest screen first
2. **Build Component Library**: Create consistent, reusable components
3. **Implement Accessibility**: Ensure keyboard navigation and screen reader support
4. **Add Micro-interactions**: Enhance with subtle animations and feedback

### Step 4: Testing & Refinement
1. **Test Accessibility**: Verify with screen readers and keyboard-only navigation
2. **Validate Responsive Design**: Test across multiple devices and screen sizes
3. **Measure Performance**: Optimize loading times and interactions
4. **Gather User Feedback**: Iterate based on real user behavior

### Step 5: Maintenance
1. **Monitor Usage Patterns**: Track how users interact with the interface
2. **Update Design System**: Evolve components based on new requirements
3. **Maintain Consistency**: Regular audits to ensure design system compliance
4. **Document Changes**: Keep design system documentation up to date

---

## Key Takeaways for AI Systems

### Design Principles
1. **Hierarchy First**: Establish clear visual hierarchy before adding decorative elements
2. **Consistency Wins**: Consistent patterns are more valuable than unique designs
3. **Accessibility Always**: Design for all users from the beginning
4. **Performance Matters**: Fast, responsive interfaces feel more polished

### Implementation Strategy
1. **System Thinking**: Build design systems, not individual screens
2. **Component-Driven**: Create reusable, composable components
3. **Progressive Enhancement**: Start with core functionality, add enhancements
4. **User-Centered**: Always prioritize user needs over aesthetic preferences

### Quality Indicators
1. **Scannable Content**: Users can quickly find what they need
2. **Predictable Interactions**: Interface behaves as users expect
3. **Graceful Degradation**: Functionality works even when enhancements fail
4. **Inclusive Design**: Interface works for users of all abilities

---

## Finishing Touches Rules

### Rule FT-01: Enhanced Default Styles
**MUST**: Improve upon default browser styles for better aesthetics

```css
/* Enhanced default button */
.enhanced-button {
  /* Remove default styles */
  border: none;
  background: none;
  padding: 0;
  margin: 0;
  
  /* Add enhanced styles */
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: 0.75rem 1.5rem;
  font-weight: 500;
  border-radius: 0.5rem;
  transition: all 0.2s ease;
  cursor: pointer;
  
  /* Primary variant */
  background: linear-gradient(135deg, #3b82f6 0%, #2563eb 100%);
  color: white;
  box-shadow: 0 1px 2px rgba(0, 0, 0, 0.05);
}

.enhanced-button:hover {
  transform: translateY(-1px);
  box-shadow: 0 4px 8px rgba(59, 130, 246, 0.3);
}

.enhanced-button:active {
  transform: translateY(0);
}

/* Enhanced form inputs */
.enhanced-input {
  /* Remove default styles */
  border: none;
  outline: none;
  background: none;
  
  /* Add enhanced styles */
  width: 100%;
  padding: 0.75rem 1rem;
  border: 2px solid #e5e7eb;
  border-radius: 0.5rem;
  background: #ffffff;
  transition: all 0.2s ease;
  font-size: 1rem;
}

.enhanced-input:focus {
  border-color: #3b82f6;
  box-shadow: 0 0 0 3px rgba(59, 130, 246, 0.1);
}

.enhanced-input::placeholder {
  color: #9ca3af;
}

/* Enhanced links */
.enhanced-link {
  color: #3b82f6;
  text-decoration: none;
  position: relative;
  transition: color 0.2s ease;
}

.enhanced-link::after {
  content: '';
  position: absolute;
  bottom: -2px;
  left: 0;
  width: 0;
  height: 2px;
  background: #3b82f6;
  transition: width 0.2s ease;
}

.enhanced-link:hover::after {
  width: 100%;
}
```

### Rule FT-02: Accent Borders & Details
**MUST**: Use subtle accent borders to add visual interest

```css
/* Accent border techniques */
.card-with-accent {
  border: 1px solid #e5e7eb;
  border-top: 3px solid #3b82f6; /* Accent border */
  border-radius: 0.5rem;
  background: white;
  padding: 1.5rem;
}

.sidebar-with-accent {
  border-right: 1px solid #e5e7eb;
  position: relative;
}

.sidebar-with-accent::after {
  content: '';
  position: absolute;
  top: 0;
  right: 0;
  width: 3px;
  height: 100%;
  background: linear-gradient(
    to bottom,
    #3b82f6,
    #8b5cf6
  );
}

/* Status indicators with accent borders */
.status-card {
  border-left: 4px solid var(--status-color);
  padding: 1rem;
  background: var(--status-bg);
}

.status-success {
  --status-color: #22c55e;
  --status-bg: #f0fdf4;
}

.status-warning {
  --status-color: #f59e0b;
  --status-bg: #fffbeb;
}

.status-error {
  --status-color: #ef4444;
  --status-bg: #fef2f2;
}
```

### Rule FT-03: Background Decoration
**MUST**: Add subtle background patterns and decorations thoughtfully

```css
/* Subtle background patterns */
.subtle-pattern {
  background-image: 
    radial-gradient(circle at 1px 1px, rgba(0,0,0,0.15) 1px, transparent 0);
  background-size: 20px 20px;
}

.grid-pattern {
  background-image: 
    linear-gradient(rgba(0,0,0,0.1) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,0,0,0.1) 1px, transparent 1px);
  background-size: 20px 20px;
}

.diagonal-lines {
  background-image: 
    repeating-linear-gradient(
      45deg,
      transparent,
      transparent 2px,
      rgba(0,0,0,0.1) 2px,
      rgba(0,0,0,0.1) 4px
    );
}

/* Gradient backgrounds */
.gradient-bg {
  background: linear-gradient(
    135deg,
    #667eea 0%,
    #764ba2 100%
  );
}

.mesh-gradient {
  background: 
    radial-gradient(at 40% 20%, hsla(228,100%,74%,1) 0px, transparent 50%),
    radial-gradient(at 80% 0%, hsla(189,100%,56%,1) 0px, transparent 50%),
    radial-gradient(at 40% 40%, hsla(355,100%,93%,1) 0px, transparent 50%);
}
```

### Rule FT-04: Empty States Design
**MUST**: Design helpful and engaging empty states

```tsx
const EmptyState = ({ 
  icon: Icon, 
  title, 
  description, 
  action, 
  actionText = "Get Started" 
}) => (
  <div className="text-center py-12 px-6 max-w-md mx-auto">
    <div className="mb-6">
      <Icon className="w-16 h-16 text-gray-400 mx-auto" />
    </div>
    
    <h3 className="text-lg font-semibold text-gray-900 mb-2">
      {title}
    </h3>
    
    <p className="text-gray-600 mb-6">
      {description}
    </p>
    
    {action && (
      <button
        onClick={action}
        className="px-6 py-3 bg-blue-600 text-white rounded-lg hover:bg-blue-700 transition-colors"
      >
        {actionText}
      </button>
    )}
  </div>
)

// Usage examples
const EmptyProjectsList = () => (
  <EmptyState
    icon={FolderIcon}
    title="No projects yet"
    description="Create your first project to get started with organizing your work."
    action={handleCreateProject}
    actionText="Create Project"
  />
)

const EmptySearchResults = ({ query }) => (
  <EmptyState
    icon={SearchIcon}
    title="No results found"
    description={`We couldn't find anything matching "${query}". Try adjusting your search terms.`}
  />
)

const EmptyInbox = () => (
  <EmptyState
    icon={InboxIcon}
    title="All caught up!"
    description="You're all set. New messages will appear here when they arrive."
  />
)
```

### Rule FT-05: Creative Border Usage
**MUST**: Minimize border usage and think creatively about separation

```tsx
// ✅ GOOD: Creative separation without borders
const CardList = ({ items }) => (
  <div className="space-y-1">
    {items.map((item, index) => (
      <div
        key={item.id}
        className={`
          p-4 transition-colors hover:bg-gray-50
          ${index % 2 === 0 ? 'bg-white' : 'bg-gray-50/50'}
        `}
      >
        <h3 className="font-semibold">{item.title}</h3>
        <p className="text-gray-600">{item.description}</p>
      </div>
    ))}
  </div>
)

// Alternative: Use spacing and shadows instead of borders
const SeparatedSections = () => (
  <div className="space-y-8">
    <section className="bg-white rounded-lg p-6 shadow-sm">
      <h2 className="text-xl font-semibold mb-4">Section One</h2>
      <p>Content here...</p>
    </section>
    
    <section className="bg-white rounded-lg p-6 shadow-sm">
      <h2 className="text-xl font-semibold mb-4">Section Two</h2>
      <p>Content here...</p>
    </section>
  </div>
)

// When borders are needed, make them purposeful
const PurposefulBorders = () => (
  <div className="border border-gray-200 rounded-lg overflow-hidden">
    <div className="bg-gray-50 px-6 py-4 border-b border-gray-200">
      <h3 className="font-semibold">Header</h3>
    </div>
    <div className="p-6">
      <p>Content with purposeful border separation</p>
    </div>
  </div>
)
```

---

## Edge Cases & User Consultation Rules

### Rule EC-01: When to Consult the User
**MUST**: Ask for user input when encountering these specific situations:

#### Content & Layout Ambiguities
```markdown
🔄 **CONSULT USER WHEN:**

1. **Unclear Content Hierarchy**
   - Multiple equally important pieces of information
   - Conflicting business priorities
   - User asks: "What should be most prominent on this page?"

2. **Ambiguous Layout Requirements**
   - Screen real estate constraints with many elements
   - Competing layout patterns could work
   - User asks: "Should this be a sidebar or top navigation?"

3. **Brand Personality Conflicts**
   - Design choices conflict with existing brand
   - Professional vs. playful tone is unclear
   - User asks: "What design personality best fits your brand?"

4. **Complex User Flows**
   - Multiple valid paths through the interface
   - Unclear user journey priorities
   - User asks: "What's the most important user action here?"

5. **Technical Constraints**
   - Performance vs. visual appeal tradeoffs
   - Platform limitations affecting design
   - User asks: "Should we prioritize loading speed or visual effects?"
```

#### User Consultation Templates
```tsx
// Template for gathering user input
const UserConsultationPrompt = {
  contentHierarchy: `
    I need to clarify the content priority for this interface. I see several important elements:
    - ${element1}
    - ${element2}  
    - ${element3}
    
    Which of these should be most prominent? What's the primary user goal?
  `,
  
  layoutChoice: `
    I have two effective layout options for this component:
    
    Option A: ${description1}
    Pros: ${pros1}
    Cons: ${cons1}
    
    Option B: ${description2}  
    Pros: ${pros2}
    Cons: ${cons2}
    
    Which better fits your users' needs and technical constraints?
  `,
  
  brandPersonality: `
    The design choices for this interface could go in different directions:
    - Professional & minimal (clean, corporate feel)
    - Friendly & approachable (rounded, colorful) 
    - Bold & modern (sharp, high contrast)
    
    What personality best represents your brand and users?
  `,
  
  technicalTradeoff: `
    I've identified a design decision that affects performance:
    
    Option 1: ${performantOption} (faster, simpler visually)
    Option 2: ${visualOption} (slower, more visually appealing)
    
    What's more important for your users: speed or visual polish?
  `
}
```

### Rule EC-02: Graceful Rule Breaking
**WHEN**: Established rules may need to be broken for specific contexts

```tsx
// Document when and why rules are broken
const RuleBreakingGuidelines = {
  // When to break spacing rules
  spacingExceptions: {
    situation: "Extremely dense data tables or dashboards",
    rule: "Use systematic spacing scale",
    exception: "Use tighter spacing for data density",
    justification: "User efficiency requires seeing more data",
    userConsent: "Ask: 'Should we prioritize data density over visual comfort?'"
  },
  
  // When to break color rules
  colorExceptions: {
    situation: "Brand colors don't meet accessibility standards",
    rule: "Use high contrast colors",
    exception: "Use brand colors with additional indicators",
    justification: "Brand consistency is critical",
    userConsent: "Ask: 'Should we use alternative indicators to maintain brand colors?'"
  },
  
  // When to break typography rules
  typographyExceptions: {
    situation: "Specialized technical content (code, formulas)",
    rule: "Use established type scale",
    exception: "Use monospace fonts and custom sizing",
    justification: "Content readability requires specialized formatting",
    userConsent: "Ask: 'Should technical content use specialized formatting?'"
  },
  
  // When to break layout rules
  layoutExceptions: {
    situation: "Creative or artistic websites",
    rule: "Follow grid-based layouts",
    exception: "Use asymmetrical or experimental layouts",
    justification: "Creative expression is the primary goal",
    userConsent: "Ask: 'Should we prioritize creative expression over conventional usability?'"
  }
}

// Template for documenting rule breaks
const RuleBreakDocumentation = ({
  component,
  brokenRule,
  reason,
  alternative,
  userApproval
}) => (`
  // ⚠️ RULE BREAK DOCUMENTATION
  // Component: ${component}
  // Broken Rule: ${brokenRule}
  // Reason: ${reason}
  // Alternative Approach: ${alternative}
  // User Approval: ${userApproval ? '✅ Approved' : '❌ Not Approved'}
  // Date: ${new Date().toISOString()}
`)
```

### Rule EC-03: Progressive Rule Application
**MUST**: Apply rules progressively based on complexity and user feedback

```typescript
// Progressive rule application system
interface DesignComplexity {
  level: 'basic' | 'intermediate' | 'advanced'
  rules: string[]
  userConsultation: boolean
}

const ProgressiveRules: DesignComplexity[] = [
  {
    level: 'basic',
    rules: [
      'Use systematic spacing',
      'Establish clear hierarchy',
      'Ensure accessibility contrast',
      'Use consistent colors'
    ],
    userConsultation: false
  },
  {
    level: 'intermediate', 
    rules: [
      'Add subtle micro-interactions',
      'Implement responsive design',
      'Use advanced typography',
      'Add depth and shadows'
    ],
    userConsultation: true // Ask before adding complexity
  },
  {
    level: 'advanced',
    rules: [
      'Custom animations',
      'Complex layout systems',
      'Advanced color theory',
      'Experimental interactions'
    ],
    userConsultation: true // Always ask for advanced features
  }
]

// User consultation for complexity
const shouldAddComplexity = (currentLevel: string, proposedLevel: string) => {
  if (proposedLevel === 'intermediate' || proposedLevel === 'advanced') {
    return `
      I can enhance this design with ${proposedLevel} features:
      ${ProgressiveRules.find(r => r.level === proposedLevel)?.rules.join(', ')}
      
      Would you like me to add these enhancements, or keep it simple?
    `
  }
  return null
}
```

### Rule EC-04: Context-Aware Rule Adaptation
**MUST**: Adapt rules based on specific use cases and contexts

```typescript
// Context-specific rule adaptations
const ContextualRules = {
  dashboard: {
    primaryRule: 'Information density over visual polish',
    adaptations: [
      'Tighter spacing for more data visibility',
      'Subtle colors to reduce visual fatigue',
      'Clear hierarchy for quick scanning'
    ],
    userConsultation: 'How much data density do your users need?'
  },
  
  marketing: {
    primaryRule: 'Visual impact over strict consistency',
    adaptations: [
      'Bolder colors and typography',
      'Creative layouts for engagement',
      'Emotional design over functional'
    ],
    userConsultation: 'Should we prioritize conversion or brand consistency?'
  },
  
  application: {
    primaryRule: 'Usability and efficiency over aesthetics',
    adaptations: [
      'Familiar patterns over innovation',
      'Fast interactions over beautiful animations',
      'Clear feedback over subtle effects'
    ],
    userConsultation: 'Are your users task-focused or exploratory?'
  },
  
  creative: {
    primaryRule: 'Expression over convention',
    adaptations: [
      'Experimental layouts encouraged',
      'Brand personality over accessibility (with user consent)',
      'Artistic elements over functional clarity'
    ],
    userConsultation: 'Should we break conventional design rules for creative impact?'
  }
}
```

### Rule EC-05: User Feedback Integration
**MUST**: Incorporate user feedback to refine design decisions

```tsx
// User feedback integration system
const UserFeedbackHandler = {
  collectFeedback: (component: string, userResponse: string) => ({
    component,
    userResponse,
    timestamp: Date.now(),
    applied: false
  }),
  
  applyFeedback: (feedback: UserFeedback) => {
    // Example feedback integration
    switch (feedback.userResponse.toLowerCase()) {
      case 'more colorful':
        return 'Increasing color saturation and adding accent colors'
      case 'simpler':
        return 'Reducing visual complexity and removing decorative elements'
      case 'professional':
        return 'Using conservative colors and typography'
      case 'playful':
        return 'Adding rounded corners, bright colors, and friendly typography'
      default:
        return `Applying user preference: ${feedback.userResponse}`
    }
  },
  
  // Template for seeking clarification
  seekClarification: (ambiguousRequest: string) => `
    I understand you want "${ambiguousRequest}". To implement this effectively, could you clarify:
    
    1. Which specific aspect should change?
    2. How dramatic should the change be?
    3. Should this apply to the whole interface or just this component?
    4. Are there any constraints I should consider?
  `
}

// Example usage in design process
const designWithUserFeedback = async (initialDesign: Design, userPreferences: UserPreferences) => {
  let currentDesign = applyBasicRules(initialDesign)
  
  // Check for user consultation triggers
  const consultationNeeded = checkConsultationTriggers(currentDesign)
  
  if (consultationNeeded.length > 0) {
    const userInput = await requestUserInput(consultationNeeded)
    currentDesign = applyUserPreferences(currentDesign, userInput)
  }
  
  // Apply progressive complexity if approved
  const complexityApproval = await requestComplexityLevel()
  currentDesign = applyComplexity(currentDesign, complexityApproval)
  
  return currentDesign
}
```

---

## Final Implementation Checklist

### For AI Systems Implementing These Rules:

#### Before Starting Design:
- [ ] Identify the primary user goal and context
- [ ] Determine design personality and constraints  
- [ ] Establish if this is basic, intermediate, or advanced complexity
- [ ] Check for any rule-breaking scenarios

#### During Design Process:
- [ ] Apply rules progressively (basic → intermediate → advanced)
- [ ] Document any rule breaks with justification
- [ ] Consult user for ambiguous decisions
- [ ] Test accessibility at each step

#### Before Finalizing:
- [ ] Verify all rules have been applied appropriately
- [ ] Confirm user consultation for complex decisions
- [ ] Document design decisions and rationale
- [ ] Provide clear handoff documentation

#### User Consultation Triggers:
- [ ] Multiple equally valid design approaches
- [ ] Brand vs. usability conflicts
- [ ] Performance vs. aesthetics tradeoffs
- [ ] Unclear content hierarchy
- [ ] Complex user journey decisions

This comprehensive UI/UX design system ensures that AI-generated interfaces are not only visually appealing but also highly functional, accessible, and user-friendly across all contexts and devices. The edge case and consultation rules ensure that when standard approaches don't fit, the AI system collaborates with users to find the best solution.