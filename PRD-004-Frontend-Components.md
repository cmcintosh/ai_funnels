# PRD-004: AI_Funnels Frontend Components

**Document Version:** 1.0  
**Last Updated:** 2026-05-08  
**Status:** Draft  
**Author:** Product Team  

---

## 1. Overview

This document defines the frontend component architecture, library structure, and specifications for the AI_Funnels visual builder and dashboard interfaces.

### 1.1 Tech Stack

- **Framework:** Next.js 15 with App Router
- **React:** Version 19 (with React Server Components)
- **Language:** TypeScript 5.x
- **Styling:** Tailwind CSS 3.x
- **Components:** shadcn/ui + Radix UI primitives
- **State:** Zustand for global, TanStack Query for server
- **Forms:** React Hook Form + Zod
- **Drag & Drop:** @dnd-kit or react-beautiful-dnd
- **Icons:** Lucide React

---

## 2. Project Structure

```
/src
├── app/                          # Next.js App Router
│   ├── (dashboard)/              # Protected routes
│   │   ├── layout.tsx           # Dashboard layout with sidebar
│   │   ├── page.tsx             # Workspace home
│   │   ├── settings/
│   │   ├── funnels/
│   │   ├── contacts/
│   │   └── analytics/
│   ├── (builder)/               # Builder routes
│   │   ├── builder/
│   │   │   ├── [funnelId]/
│   │   │   │   └── page/
│   │   │   │       └── [pageId]/
│   │   │   │           └── page.tsx
│   ├── (public)/                # Public marketing site
│   ├── (funnel)/               # Public funnel renderer
│   │   └── p/
│   │       └── [funnelSlug]/
│   │           └── page.tsx
│   └── api/                      # API routes
│
├── components/
│   ├── ui/                       # shadcn/ui components
│   ├── builder/                  # Builder-specific
│   ├── dashboard/               # Dashboard components
│   ├── ai/                       # AI interface components
│   ├── forms/                    # Custom form components
│   └── shared/                   # Shared/generic
│
├── lib/                          # Utilities & configs
│   ├── api/                      # API clients
│   ├── hooks/                    # Custom React hooks
│   ├── stores/                   # Zustand stores
│   ├── utils/                    # Helper functions
│   ├── ai/                       # AI integration
│   └── validations/              # Zod schemas
│
├── types/                        # Global TypeScript types
├── styles/                       # Global styles
└── public/                       # Static assets
```

---

## 3. Component Architecture

### 3.1 Component Categories

```
┌─────────────────────────────────────────────────────────────┐
│                   COMPONENT HIERARCHY                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  UI Primitives (shadcn/ui)                                  │
│  ├── Button, Input, Select, Dialog, etc.                   │
│                                                              │
│  Feature Components                                          │
│  ├── Builder Components                                      │
│  │   ├── Canvas                                              │
│  │   ├── Sidebar                                             │
│  │   ├── Toolbar                                             │
│  │   ├── Properties Panel                                      │
│  │   └── Element Library                                      │
│  ├── Dashboard Components                                     │
│  │   ├── WorkspaceSwitcher                                    │
│  │   ├── FunnelGrid                                           │
│  │   ├── Analytics Charts                                      │
│  │   └── ContactList                                           │
│  └── AI Components                                             │
│      ├── AIPromptPanel                                         │
│      ├── AIGenerationProgress                                  │
│      └── AISuggestionCard                                      │
│                                                                │
│  Composite Components                                          │
│  ├── FunnelBuilder (top-level)                                 │
│  ├── DashboardLayout                                             │
│  └── PublicFunnelRenderer                                          │
│                                                                      │
└──────────────────────────────────────────────────────────────────────┘
```

### 3.2 Rendering Strategy

| Component | Rendering Mode | Rationale |
|-----------|---------------|-----------|
| Dashboard Layout | RSC (Server) | Static structure, SEO-friendly |
| Analytics Charts | Client | Interactive, requires browser |
| Builder Canvas | Client | Drag-drop requires DOM access |
| Public Funnel | RSC + Client | Static pages with dynamic elements |
| AI Dialog | Client | Real-time streaming response |

---

## 4. Core Components

### 4.1 Layout Components

#### DashboardLayout

Top-level layout for authenticated routes.

```typescript
// components/dashboard/DashboardLayout.tsx

interface DashboardLayoutProps {
  children: React.ReactNode;
  workspaceId: string;
}

interface SidebarNavItem {
  label: string;
  href: string;
  icon: LucideIcon;
  badge?: number;
  children?: SidebarNavItem[];
}

interface DashboardLayoutState {
  sidebarCollapsed: boolean;
  currentWorkspace: Workspace | null;
  notifications: Notification[];
}

export function DashboardLayout({ 
  children, 
  workspaceId 
}: DashboardLayoutProps) {
  // Renders:
  // - Header with workspace switcher, search, user menu
  // - Collapsible sidebar with navigation
  // - Main content area
  // - AI assistant floating button
}
```

**Structure:**
```
┌────────────────────────────────────────────────────────────────┐
│ Header: Logo | Workspace Switcher | Search | Bell | Avatar     │
├──────────┬─────────────────────────────────────────────────────┤
│          │                                                     │
│ Sidebar  │              Main Content Area                    │
│          │                                                     │
│ Funnels  │                                                     │
│ Contacts │              (children prop)                        │
│ Campaigns│                                                     │
│ Analytics│                                                     │
│ Settings │                                                     │
│          │                                                     │
├──────────┴─────────────────────────────────────────────────────┤
│ AI Assistant (floating action button)                          │
└────────────────────────────────────────────────────────────────┘
```

---

### 4.2 Builder Components

#### BuilderCanvas

The drag-and-drop canvas where users build pages.

```typescript
// components/builder/BuilderCanvas.tsx

interface BuilderCanvasProps {
  pageId: string;
  funnelId: string;
  initialElements: Element[];
  mode: 'edit' | 'preview' | 'code';
}

interface BuilderCanvasState {
  elements: Element[];
  selectedIds: string[];
  hoveredId: string | null;
  draggedItem: DraggedItem | null;
  zoom: number;
  view: 'desktop' | 'tablet' | 'mobile';
  showGuides: boolean;
  snapToGrid: boolean;
}

interface DraggedItem {
  type: 'element' | 'new-element';
  id?: string;
  elementType?: string;
  data: unknown;
}
```

**Key Features:**
- Drag-to-reorder elements
- Drop-to-add new elements
- Multi-select with Cmd+Click
- Resize handles on selected elements
- Snap-to-grid alignment
- View toggles (Desktop/Tablet/Mobile)
- Zoom controls (50% - 200%)
- Rulers and guides
- Canvas minimap

**Rendering:**
```tsx
export function BuilderCanvas({ pageId, initialElements }: BuilderCanvasProps) {
  const { elements } = useBuilderStore();
  
  return (
    <DndContext onDragEnd={handleDragEnd} onDragStart={handleDragStart}>
      <div className="canvas-container" ref={canvasRef}>
        <div className="canvas" style={{ transform: `scale(${zoom})` }}>
          <SortableContext items={elements} strategy={rectSortingStrategy}>
            {elements.map(element => (
              <CanvasElement 
                key={element.id}
                element={element}
                isSelected={selectedIds.includes(element.id)}
              />
            ))}
          </SortableContext>
        </div>
        <Guides visible={showGuides} />
        <Rulers />
        <MiniMap />
      </div>
    </DndContext>
  );
}
```

---

#### ElementLibrary

Sidebar component with draggable element types.

```typescript
// components/builder/ElementLibrary.tsx

interface ElementCategory {
  id: string;
  label: string;
  icon: LucideIcon;
  elements: LibraryElement[];
}

interface LibraryElement {
  type: ElementType;
  label: string;
  description: string;
  icon: LucideIcon;
  preview: React.ReactNode;
  defaultStyles: Partial<ElementStyles>;
  defaultContent: ElementContent;
  isAiPowered?: boolean;
}

const elementCategories: ElementCategory[] = [
  {
    id: 'layout',
    label: 'Layout',
    elements: [
      { type: 'section', label: 'Section', ... },
      { type: 'row', label: 'Row', ... },
      { type: 'column', label: 'Column', ... },
    ]
  },
  {
    id: 'content',
    label: 'Content',
    elements: [
      { type: 'heading', label: 'Heading', ... },
      { type: 'text', label: 'Text Block', ... },
      { type: 'image', label: 'Image', ... },
      { type: 'video', label: 'Video', ... },
    ]
  },
  {
    id: 'interactive',
    label: 'Interactive',
    elements: [
      { type: 'button', label: 'Button', ... },
      { type: 'form', label: 'Form', ... },
      { type: 'countdown', label: 'Countdown', ... },
    ]
  },
  {
    id: 'commerce',
    label: 'Commerce',
    elements: [
      { type: 'checkout', label: 'Checkout', ... },
      { type: 'orderBump', label: 'Order Bump', ... },
      { type: 'upsell', label: 'Upsell', ... },
      { type: 'pricing', label: 'Pricing Table', ... },
    ]
  },
  {
    id: 'ai',
    label: 'AI-Powered',
    elements: [
      { type: 'aiGenerated', label: 'AI Generated', isAiPowered: true },
      { type: 'testimonial', label: 'AI Testimonial', isAiPowered: true },
      { type: 'faq', label: 'AI FAQ', isAiPowered: true },
    ]
  }
];
```

---

#### PropertiesPanel

Right sidebar for editing selected element properties.

```typescript
// components/builder/PropertiesPanel.tsx

interface PropertiesPanelProps {
  selectedElementIds: string[];
}

interface PropertySection {
  id: string;
  label: string;
  icon: LucideIcon;
  render: () => React.ReactNode;
}

// Sections based on selected element types
const propertySections: Record<ElementType, PropertySection[]> = {
  button: [
    { id: 'content', label: 'Content', icon: Type, render: ButtonContentPanel },
    { id: 'appearance', label: 'Appearance', icon: Palette, render: AppearancePanel },
    { id: 'layout', label: 'Layout', icon: LayoutGrid, render: LayoutPanel },
    { id: 'actions', label: 'Actions', icon: MousePointer, render: ActionsPanel },
    { id: 'effects', label: 'Effects', icon: Sparkles, render: EffectsPanel },
  ],
  section: [
    { id: 'layout', label: 'Layout', icon: LayoutGrid, render: LayoutPanel },
    { id: 'background', label: 'Background', icon: Image, render: BackgroundPanel },
    { id: 'spacing', label: 'Spacing', icon: Move, render: SpacingPanel },
    { id: 'visibility', label: 'Visibility', icon: Eye, render: VisibilityPanel },
  ],
  // ... other element types
};
```

---

#### BuilderToolbar

Top toolbar for builder actions.

```typescript
// components/builder/BuilderToolbar.tsx

interface BuilderToolbarProps {
  pageId: string;
  funnelId: string;
}

interface ToolbarState {
  isDirty: boolean;
  isSaving: boolean;
  lastSaved: Date | null;
  undoStack: Element[][];
  redoStack: Element[][];
  view: 'desktop' | 'tablet' | 'mobile';
  zoom: number;
}

// Toolbar Actions:
// - Undo/Redo (with keyboard shortcuts Cmd+Z/Cmd+Shift+Z)
// - Device view toggle (Desktop/Tablet/Mobile)
// - Zoom controls
// - Preview button
// - Save status indicator
// - Publish button
// - AI Assistant button
// - Settings button
```

---

#### ElementTree

Navigation tree showing page structure.

```typescript
// components/builder/ElementTree.tsx

interface ElementTreeProps {
  elements: Element[];
  selectedIds: string[];
  onSelect: (id: string, multi?: boolean) => void;
  onVisibilityToggle: (id: string) => void;
}

// Features:
// - Hierarchical tree view
// - Drag to reorder
// - Click to select element
// - Eye icon to toggle visibility
// - Lock icon for locked elements
// - Expand/collapse sections
```

---

### 4.3 AI Components

#### AIPromptPanel

Floating panel or sidebar for AI interactions.

```typescript
// components/ai/AIPromptPanel.tsx

interface AIPromptPanelProps {
  mode: 'sidebar' | 'floating' | 'modal';
  context?: {
    funnelId?: string;
    pageId?: string;
    selectedElements?: string[];
  };
}

interface PromptMode {
  id: 'generate' | 'improve' | 'rewrite' | 'custom';
  label: string;
  description: string;
  icon: LucideIcon;
}

interface PromptHistory {
  id: string;
  prompt: string;
  type: AIGenerationType;
  status: AIJobStatus;
  result?: AIResult;
  createdAt: Date;
}
```

**Presets:**
```typescript
const promptPresets = [
  {
    category: 'Copywriting',
    prompts: [
      'Generate 5 compelling headlines for this section',
      'Write a benefit-focused product description',
      'Create urgency-focused CTA copy',
    ]
  },
  {
    category: 'Design',
    prompts: [
      'Make the CTA button more eye-catching',
      'Generate a color scheme for wellness industry',
      'Optimize this section for mobile viewing',
    ]
  },
  {
    category: 'Optimization',
    prompts: [
      'Analyze this page and suggest improvements',
      'What elements should I A/B test here?',
      'Predict my conversion rate and suggest fixes',
    ]
  },
];
```

---

#### AIGenerationProgress

Progress indicator for AI operations.

```typescript
// components/ai/AIGenerationProgress.tsx

interface AIGenerationProgressProps {
  job: AIJob;
  onComplete?: (result: AIResult) => void;
  onError?: (error: Error) => void;
}

interface AIJob {
  id: string;
  type: 'funnel' | 'copy' | 'image' | 'layout';
  status: 'queued' | 'processing' | 'completed' | 'failed';
  progress: number;
  currentStep: string;
  estimatedDuration: number;
  partialResult?: Partial<AIResult>;
}

// Visual States:
// - Queued: Spinner + "Waiting in queue..."
// - Processing: Progress bar + step descriptions
// - Completed: Success animation + result preview
// - Failed: Error message + retry button
```

---

#### AISuggestionCard

Card showing AI optimization suggestions.

```typescript
// components/ai/AISuggestionCard.tsx

interface AISuggestionCardProps {
  suggestion: AISuggestion;
  onApply: () => void;
  onDismiss: () => void;
  onPreview: () => void;
}

interface AISuggestion {
  id: string;
  type: 'copy' | 'design' | 'layout' | 'strategy';
  title: string;
  description: string;
  confidence: number; // 0-100
  expectedImpact: string; // e.g., "+15% conversion"
  effort: 'low' | 'medium' | 'high';
  preview?: React.ReactNode;
  currentValue?: string;
  suggestedValue?: string;
}
```

---

### 4.4 Element Components

#### Element Renderers

Each element type has a renderer component.

```typescript
// components/builder/elements/HeadingElement.tsx

interface HeadingElementProps {
  element: Element;
  isSelected: boolean;
  isPreview?: boolean;
}

export function HeadingElement({ 
  element, 
  isSelected 
}: HeadingElementProps) {
  return (
    <ElementWrapper 
      element={element}
      isSelected={isSelected}
      className="heading-element"
    >
      <Heading
        as={element.content.level}
        style={element.styles}
      >
        {element.content.text}
      </Heading>
      <ElementToolbar visible={isSelected} />
    </ElementWrapper>
  );
}
```

---

## 5. Element Library

### 5.1 Layout Elements

| Element | Description | Key Props |
|---------|-------------|-----------|
| **Section** | Full-width container | height, padding, background |
| **Row** | Horizontal container | columns, gap, alignment |
| **Column** | Vertical container | width, offset, order |
| **Container** | Generic container | maxWidth, padding, border |
| **Spacer** | Empty space | height, responsiveHeight |

### 5.2 Content Elements

| Element | Description | Key Props |
|---------|-------------|-----------|
| **Heading** | H1-H6 text | level, text, color |
| **Text** | Paragraph text | content, richText, fontSize |
| **Image** | Image display | src, alt, aspectRatio |
| **Video** | Embedded video | videoUrl, provider, autoplay |
| **Icon** | Icon display | iconName, size, color |
| **HTML** | Raw HTML | html, sandbox |
| **Divider** | Horizontal line | width, style, margin |

### 5.3 Interactive Elements

| Element | Description | Key Props |
|---------|-------------|-----------|
| **Button** | Clickable button | text, style, action |
| **Form** | Form container | fields, submitAction |
| **Input** | Text input | type, placeholder, validation |
| **Select** | Dropdown | options, placeholder |
| **Checkbox** | Multi-select | label, checked |
| **Radio** | Single select | options, layout |
| **Countdown** | Time countdown | endDate, format, style |
| **Progress** | Progress bar | value, max, style |
| **Rating** | Star rating | value, max, readOnly |

### 5.4 Commerce Elements

| Element | Description | Key Props |
|---------|-------------|-----------|
| **Checkout** | Payment form | products, shipping, taxes |
| **OrderBump** | Checkout upsell | product, position |
| **Upsell** | Post-purchase offer | product, timer, discount |
| **PricingTable** | Price comparison | plans, highlight, billing |
| **AddToCart** | Cart button | product, quantity |
| **CartWidget** | Mini cart | position, showCount |

### 5.5 AI-Powered Elements

| Element | Description | Key Props |
|---------|-------------|-----------|
| **AIHeadline** | Generated headline | prompt, tone, variations |
| **AITestimonial** | Dynamic social proof | source, autoRotate |
| **AIFAQ** | Generated FAQ | topic, questions |
| **AIPersonalized** | Dynamic content | rules, fallback |
| **AISmartOffer** | Dynamic upsell | products, algorithm |

---

## 6. Component Props Interfaces

### 6.1 Builder Store Types

```typescript
// stores/builder-store.ts

interface BuilderState {
  // Current context
  workspaceId: string;
  funnelId: string;
  pageId: string;
  
  // Elements
  elements: Element[];
  selectedIds: string[];
  hoveredId: string | null;
  
  // UI State
  zoom: number;
  view: 'desktop' | 'tablet' | 'mobile';
  showGuides: boolean;
  showGrid: boolean;
  snapToGrid: boolean;
  
  // AI State
  aiPanelOpen: boolean;
  aiJob: AIJob | null;
  aiSuggestions: AISuggestion[];
  
  // History
  history: HistoryState[];
  historyIndex: number;
  
  // Actions
  addElement: (element: Element, parentId?: string, index?: number) => void;
  updateElement: (id: string, updates: Partial<Element>) => void;
  removeElement: (id: string) => void;
  moveElement: (id: string, newParentId: string, newIndex: number) => void;
  setSelectedIds: (ids: string[]) => void;
  setZoom: (zoom: number) => void;
  setView: (view: 'desktop' | 'tablet' | 'mobile') => void;
  undo: () => void;
  redo: () => void;
}
```

### 6.2 Element Types

```typescript
// types/elements.ts

interface Element {
  id: string;
  type: ElementType;
  name?: string;
  
  // Hierarchy
  parentId: string | null;
  sortOrder: number;
  
  // Content
  content: ElementContent;
  
  // Styling
  styles: ElementStyles;
  responsiveStyles: ResponsiveStyles;
  
  // Behavior
  visibility: VisibilitySettings;
  animation: AnimationSettings;
  actions: ElementAction[];
  
  // Metadata
  customAttributes?: Record<string, string>;
  aiGenerated?: boolean;
  locked?: boolean;
  hidden?: boolean;
}

type ElementType = 
  // Layout
  | 'section' | 'row' | 'column' | 'container' | 'spacer'
  // Content
  | 'heading' | 'text' | 'image' | 'video' | 'icon' | 'html' | 'divider'
  // Interactive
  | 'button' | 'form' | 'input' | 'select' | 'checkbox' | 'radio' | 'countdown' | 'progress' | 'rating'
  // Commerce
  | 'checkout' | 'orderBump' | 'upsell' | 'pricingTable' | 'addToCart' | 'cartWidget'
  // AI
  | 'aiGenerated' | 'smartOffer';

interface ElementStyles {
  // Layout
  display?: 'block' | 'flex' | 'grid' | 'none';
  position?: 'static' | 'relative' | 'absolute' | 'fixed' | 'sticky';
  width?: string;
  height?: string;
  
  // Spacing
  margin?: string;
  padding?: string;
  
  // Typography
  fontFamily?: string;
  fontSize?: string;
  fontWeight?: string;
  lineHeight?: string;
  color?: string;
  textAlign?: 'left' | 'center' | 'right' | 'justify';
  
  // Background
  backgroundColor?: string;
  backgroundImage?: string;
  backgroundSize?: 'cover' | 'contain' | 'auto';
  backgroundPosition?: string;
  
  // Border
  borderWidth?: string;
  borderStyle?: 'solid' | 'dashed' | 'dotted' | 'none';
  borderColor?: string;
  borderRadius?: string;
  
  // Effects
  opacity?: number;
  boxShadow?: string;
  transform?: string;
  transition?: string;
}

type ResponsiveStyles = {
  mobile?: Partial<ElementStyles>;
  tablet?: Partial<ElementStyles>;
  desktop?: Partial<ElementStyles>;
};

interface VisibilitySettings {
  desktop?: boolean;
  tablet?: boolean;
  mobile?: boolean;
  conditions?: VisibilityCondition[];
}

interface ElementAction {
  id: string;
  event: 'click' | 'hover' | 'scroll' | 'load' | 'visible';
  action: 'navigate' | 'show' | 'hide' | 'toggle' | 'scrollTo' | 'popup' | 
          'submitForm' | 'addToCart' | 'toggleCart' | 'custom';
  target?: string;
  delay?: number;
  customData?: Record<string, unknown>;
}
```

---

## 7. Dashboard Components

### 7.1 Analytics Components

#### FunnelStatsCard

```typescript
// components/dashboard/FunnelStatsCard.tsx

interface FunnelStatsCardProps {
  funnelId: string;
  period: '7d' | '30d' | '90d' | '1y' | 'all';
}

interface FunnelStats {
  visitors: number;
  uniqueVisitors: number;
  conversions: number;
  conversionRate: number;
  revenue: number;
  averageOrderValue: number;
  topSources: { source: string; visitors: number; conversionRate: number }[];
  trend: { date: string; visitors: number; conversions: number }[];
}
```

#### ConversionChart

```typescript
// components/dashboard/ConversionChart.tsx

interface ConversionChartProps {
  data: { date: string; visitors: number; conversions: number }[];
  type: 'line' | 'bar' | 'area';
  showTrend?: boolean;
  showPrediction?: boolean;
}

// Uses Recharts or Chart.js
```

### 7.2 Data Table Components

#### FunnelDataTable

```typescript
// components/dashboard/FunnelDataTable.tsx

interface FunnelDataTableProps {
  funnels: Funnel[];
  onEdit: (funnel: Funnel) => void;
  onDelete: (funnel: Funnel) => void;
  onDuplicate: (funnel: Funnel) => void;
  onViewStats: (funnel: Funnel) => void;
}

// Features:
// - Sortable columns
// - Row actions (Edit, Delete, Duplicate, Stats)
// - Bulk actions
// - Pagination
// - Search
// - Filters
```

---

## 8. Preview Mode

### 8.1 Preview Component

```typescript
// components/builder/PreviewMode.tsx

interface PreviewModeProps {
  pageId: string;
  funnelId: string;
  elements: Element[];
}

// Renders:
// - Public-facing version of page
// - Device frame (Desktop/Tablet/Mobile)
// - QR code for mobile testing
// - Shareable link
// - Debug tools (view as different personas)
```

### 8.2 Public Funnel Renderer

```typescript
// app/(funnel)/p/[funnelSlug]/page.tsx

interface FunnelPageProps {
  params: { funnelSlug: string };
}

// Server component that:
// 1. Validates funnel slug
// 2. Fetches funnel configuration
// 3. Applies A/B test bucketing
// 4. Renders appropriate page variant
// 5. Injects analytics tracking
// 6. Applies personalization rules
```

---

## 9. Accessibility

### 9.1 WCAG Compliance

| Feature | Implementation |
|---------|---------------|
| Keyboard Navigation | Full tab support, focus indicators |
| Screen Reader | ARIA labels, semantic HTML |
| Color Contrast | 4.5:1 minimum, tool validates |
| Focus Management | Trap focus in modals, return focus |
| Motion | Respect prefers-reduced-motion |
| Alt Text | Required for images in builder |

### 9.2 Builder Accessibility Features

```typescript
// Keyboard shortcuts
const keyboardShortcuts = {
  'Cmd+S': 'Save',
  'Cmd+Z': 'Undo',
  'Cmd+Shift+Z': 'Redo',
  'Cmd+D': 'Duplicate',
  'Delete': 'Delete selected',
  'Cmd+A': 'Select all',
  'Esc': 'Deselect',
  'Arrow keys': 'Nudge selected',
  'Cmd+Arrow': 'Move in hierarchy',
};
```

---

## 10. Performance Considerations

### 10.1 Optimization Strategies

| Strategy | Implementation |
|----------|---------------|
| Virtual Scrolling | For large element lists |
| Debounced Inputs | Property inputs, auto-save |
| Memoization | React.memo for static elements |
| Code Splitting | Lazy load builder in modal |
| Image Optimization | Next.js Image component |
| Web Workers | For heavy computations |

### 10.2 State Management Optimization

```typescript
// Use Zustand selectors for granular re-renders
const useElementById = (id: string) => 
  useBuilderStore(state => state.elements.find(e => e.id === id));

// Batch updates for element operations
batch(() => {
  updateElement(id1, updates1);
  updateElement(id2, updates2);
  moveElement(id3, newParent, newIndex);
});
```

---

## Appendix: Component Checklist

### Builder Components
- [ ] BuilderCanvas
- [ ] ElementLibrary
- [ ] PropertiesPanel
- [ ] BuilderToolbar
- [ ] ElementTree
- [ ] ElementWrapper
- [ ] CanvasMiniMap
- [ ] CanvasRulers
- [ ] CanvasGuides
- [ ] PreviewFrame
- [ ] DeviceSwitcher
- [ ] ZoomControls

### AI Components
- [ ] AIPromptPanel
- [ ] AIGenerationProgress
- [ ] AISuggestionCard
- [ ] AIFeedbackDialog

### Dashboard Components
- [ ] DashboardLayout
- [ ] WorkspaceSwitcher
- [ ] FunnelGrid
- [ ] FunnelDataTable
- [ ] FunnelStatsCard
- [ ] ConversionChart
- [ ] RevenueChart
- [ ] TrafficSourceChart
- [ ] ContactList
- [ ] CampaignList
- [ ] AnalyticsDashboard

### Form Components
- [ ] FormBuilder
- [ ] SmartField
- [ ] ValidationMessage
- [ ] ConditionalLogicBuilder

### Commerce Components
- [ ] CheckoutForm
- [ ] OrderBump
- [ ] UpsellDialog
- [ ] PricingTable
- [ ] CartWidget

---

**Document Approval:**

| Role | Name | Date | Status |
|------|------|------|--------|
| Frontend Lead | TBD | | Pending |
| UX Designer | TBD | | Pending |
| Product Manager | TBD | | Pending |
