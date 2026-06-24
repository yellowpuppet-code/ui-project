# UI Component Contracts: Artist Portfolio Web Application

**Created**: 2026-06-17  
**Plan Reference**: [plan.md](../plan.md)

---

## Public Components (Exported for Reuse)

### GalleryGrid

**Purpose**: Responsive grid layout for displaying artwork cards with lazy loading.

**Location**: `src/components/gallery/GalleryGrid.tsx`

**Props**:

```typescript
interface GalleryGridProps {
  artworks: Artwork[];
  onArtworkClick?: (artwork: Artwork) => void;
  columnCount?: { mobile: number; tablet: number; desktop: number };
  isLoading?: boolean;
  gap?: 'sm' | 'md' | 'lg'; // CSS gap between items
}
```

**Behavior**:
- Renders artworks in responsive grid (3 cols mobile, 4 cols tablet, 5 cols desktop)
- Lazy-loads images via `ImageOptimizer` component
- Supports click handlers for navigation or modal opens
- Shows loading skeleton during data fetch
- Keyboard accessible: Tab to focus cards, Enter to open

**Example**:

```tsx
<GalleryGrid
  artworks={artworks}
  onArtworkClick={(art) => router.push(`/artwork/${art.id}`)}
  columnCount={{ mobile: 2, tablet: 3, desktop: 4 }}
/>
```

---

### ArtworkCard

**Purpose**: Individual artwork display card with image, title, and metadata.

**Location**: `src/components/gallery/ArtworkCard.tsx`

**Props**:

```typescript
interface ArtworkCardProps {
  artwork: Artwork;
  isLoading?: boolean;
  onClick?: () => void;
  showMetadata?: boolean; // Show year, medium, price on card
}
```

**Behavior**:
- Displays artwork thumbnail via `ImageOptimizer`
- Shows title overlay on hover (desktop) or always (mobile)
- Loading state: skeleton placeholder
- Click handler for navigation
- Hover effect: subtle scale or shadow increase

**Accessibility**:
- `role="button"` or use as clickable link
- `aria-label` includes artwork title
- Keyboard focusable with visible focus ring

---

### ImageOptimizer

**Purpose**: Wrapper for Cloudinary images with automatic optimization, responsive sizing, and lazy loading.

**Location**: `src/components/common/ImageOptimizer.tsx`

**Props**:

```typescript
interface ImageOptimizerProps {
  publicId: string;                          // Cloudinary public ID
  alt: string;                               // Alt text (required)
  aspectRatio?: string;                      // e.g., "16/9", "4/3", "1/1"
  width?: number;                            // Width in pixels
  height?: number;                           // Height in pixels
  sizes?: string;                            // Responsive breakpoints
  quality?: 'auto' | 'best' | 'good' | 'eco'; // Quality level
  className?: string;                        // Tailwind CSS classes
  priority?: boolean;                        // Eager load (for hero image)
}
```

**Features**:
- Auto-format negotiation (WebP, AVIF fallback to JPG)
- Responsive srcset generation based on breakpoints
- Lazy loading by default (eager if priority=true)
- Placeholder blur for progressive rendering
- Tailwind-compatible sizing

**Example**:

```tsx
<ImageOptimizer
  publicId="artist-portfolio/mountain-landscape"
  alt="Mountain Landscape painting"
  aspectRatio="4/3"
  sizes="(max-width: 768px) 100vw, 50vw"
  quality="auto"
  className="rounded-lg shadow-md"
/>
```

---

### CategoryFilter

**Purpose**: Dropdown or button group for filtering artworks by category.

**Location**: `src/components/gallery/CategoryFilter.tsx`

**Props**:

```typescript
interface CategoryFilterProps {
  categories: Category[];
  selected?: string; // Selected category slug
  onChange: (slug: string) => void;
  displayMode?: 'dropdown' | 'buttons'; // UI mode
}
```

**Behavior**:
- Dropdown mode: `<select>` element with category options
- Buttons mode: Horizontal button group with active state styling
- All artworks shown when no category selected
- Updates gallery in real-time

**Accessibility**:
- Semantic `<select>` or `<fieldset>` + `<legend>`
- Keyboard navigation: Tab to buttons, Space/Enter to select
- ARIA labels and descriptions
- Focus indicators visible

---

### UploadZone

**Purpose**: Drag-and-drop image upload interface for admin panel.

**Location**: `src/components/admin/UploadZone.tsx`

**Props**:

```typescript
interface UploadZoneProps {
  onUploadComplete: (image: UploadedImage) => void;
  onError?: (error: Error) => void;
  acceptedFormats?: string[]; // e.g., [".jpg", ".png", ".webp"]
  maxSize?: number;           // Max file size in bytes
  multiple?: boolean;         // Allow multiple file selection
}
```

**Behavior**:
- Drag-and-drop target with visual feedback (border highlight)
- Click to browse files
- Progress indicator during upload
- Shows file name and size
- Error messages for invalid formats or size
- Retry on failure

**Accessibility**:
- Keyboard accessible: Tab to zone, Space to open file picker
- `aria-label` and `aria-describedby` for context
- Error messages announced to screen readers

---

### MetadataEditor

**Purpose**: Form for editing artwork metadata (title, description, category, year, dimensions, price).

**Location**: `src/components/admin/MetadataEditor.tsx`

**Props**:

```typescript
interface MetadataEditorProps {
  artwork?: Artwork;                    // Existing artwork for edit mode
  categories: Category[];               // Available categories
  onSave: (metadata: ArtworkMetadata) => Promise<void>;
  onCancel?: () => void;
  isLoading?: boolean;                  // Disable during submission
}
```

**Fields**:
- Title (text input, required)
- Description (rich text editor)
- Category (dropdown, required)
- Year (number input, optional)
- Dimensions (text input, format "WxH (unit)", optional)
- Medium (text input, optional)
- Price (number input, optional)
- isFeatured (checkbox)

**Behavior**:
- Validation in real-time (show errors inline)
- Save button disabled until valid
- Confirmation on unsaved changes before navigation
- Clear visual feedback on save success/error

---

### CollectionManager

**Purpose**: Table-based artwork list management with search, filtering, and batch actions.

**Location**: `src/components/admin/CollectionManager.tsx`

**Props**:

```typescript
interface CollectionManagerProps {
  artworks: Artwork[];
  onEdit: (artwork: Artwork) => void;
  onDelete: (id: string) => Promise<void>;
  onReorder: (artworks: Artwork[]) => Promise<void>;
  isLoading?: boolean;
}
```

**Features**:
- Table with columns: Thumbnail, Title, Category, Year, Actions
- Search by title (real-time filter)
- Pagination (10, 25, 50 items per page)
- Batch actions: Delete multiple, Reorder via drag-and-drop
- Status indicators (featured/archived)
- Sort by title, year, or date created

**Behavior**:
- Edit: Click row or Edit button → open MetadataEditor modal
- Delete: Confirmation dialog before removal
- Reorder: Drag rows to change display order (saves on drop)

---

## Admin Components (Protected Routes)

All admin components behind authenticated `/admin` routes with session validation.

### AdminLayout

**Purpose**: Wrapper layout for admin routes with sidebar navigation, logout button, and session management.

**Location**: `src/components/admin/AdminLayout.tsx`

**Features**:
- Sidebar with links: Dashboard, Upload, Manage Collection, Settings
- Header with artist name and Logout button
- Session expiry warning (30 min before expiry)
- Responsive: Sidebar collapses on mobile to hamburger menu

---

## Accessibility Requirements (WCAG 2.1 AA)

All components must meet:

- **Semantic HTML**: Use proper heading levels, `<button>` for clickable elements, `<form>` for input groups
- **Color Contrast**: Minimum 4.5:1 for text, 3:1 for UI components
- **Keyboard Navigation**: All interactive elements accessible via Tab key
- **Focus Indicators**: Visible `:focus-visible` ring via Tailwind `focus:ring-2 focus:ring-offset-2`
- **ARIA Attributes**: `aria-label`, `aria-describedby`, `aria-current` for navigation, `role` for custom widgets
- **Image Alt Text**: Every image has descriptive alt text; build-time validation via Next.js Image component
- **Error Messages**: Clear, actionable messages linked to form fields via `aria-describedby`
- **Loading States**: `aria-busy="true"` or `aria-live="polite"` announcements
- **Screen Reader Testing**: Tested with NVDA (Windows) and VoiceOver (macOS)

---

## Performance Guidelines

- Components must not exceed 10KB gzipped individually
- Use React.memo for expensive child components
- Implement lazy loading for images via IntersectionObserver
- Virtualize long lists (CollectionManager with 100+ items)
- Avoid prop drilling; use Context API or Zustand for state

---

## Testing Requirements

Each component must include:

- Unit tests via Vitest (component logic)
- Integration tests via React Testing Library (user interactions)
- Accessibility tests via axe-core
- Visual regression tests (optional, via Chromatic)

Minimum coverage: 80% for components, 90% for critical paths (Upload, Gallery)
