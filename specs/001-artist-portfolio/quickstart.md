# Quickstart Validation Guide: Artist Portfolio Web Application

**Created**: 2026-06-17  
**Plan Reference**: [plan.md](plan.md)  
**Data Model**: [data-model.md](data-model.md)

This guide documents end-to-end validation scenarios proving the feature works correctly. Each scenario is independently runnable and doesn't depend on others.

---

## Prerequisites

- Node.js 18+, npm or yarn installed
- `.env.local` configured with:
  - `NEXT_PUBLIC_SANITY_PROJECT_ID=<project-id>`
  - `NEXT_PUBLIC_SANITY_DATASET=production`
  - `SANITY_API_TOKEN=<token>`
  - `CLOUDINARY_CLOUD_NAME=<name>`
  - `CLOUDINARY_API_KEY=<key>`
  - `CLOUDINARY_API_SECRET=<secret>`
  - `NEXTAUTH_SECRET=<generated-secret>`
  - `ADMIN_PASSWORD_HASH=<bcrypt-hash>`
- Local development server running: `npm run dev`
- Sanity studio running (separate or via Vercel sync)

---

## Scenario 1: Gallery Discovery Flow (Public Gallery)

**Goal**: Verify visitors can load homepage, browse categories, and view artwork details.

**Duration**: 5 minutes

### Setup

1. Create 3 sample artworks in Sanity with different categories:
   - Artwork 1: "Mountain Landscape" (Paintings, 2024)
   - Artwork 2: "Forest Stream" (Photography, 2023)
   - Artwork 3: "Ceramic Vase" (Crafts, 2024)
   
   Use high-quality test images (min 2000x1500px) for visual assessment.

2. Create 3 categories:
   - "Paintings" (displayOrder: 1)
   - "Photography" (displayOrder: 2)
   - "Crafts" (displayOrder: 3)

### Validation Steps

**Step 1: Load Homepage**

```bash
# Navigate to http://localhost:3000
# Verify:
✓ Hero section displays with featured artwork image (high quality)
✓ Category navigation bar visible
✓ Footer with artist info displays correctly
✓ Navigation is responsive on mobile (sidebar/hamburger on <768px)
```

**Step 2: Browse Gallery**

```bash
# On homepage, scroll to gallery section
# Verify:
✓ All 3 artworks load and display as thumbnails
✓ Grid layout adapts to screen size (2 cols mobile, 3 cols tablet, 4 cols desktop)
✓ Images are not pixelated or compressed (quality preserved)
✓ Lazy loading: images below fold load as you scroll
✓ Hover effect shows artwork title overlay (desktop only)
```

**Step 3: Filter by Category**

```bash
# Click "Paintings" in category filter
# Verify:
✓ Gallery updates to show only artwork 1
✓ Count updates: "Paintings (1)"
✓ Animation smooth, no layout shift

# Click "Photography"
# Verify:
✓ Gallery updates to show only artwork 2
✓ Filter reflects selection (button/dropdown active state)

# Click "All" or reset filter
# Verify:
✓ All 3 artworks display again
```

**Step 4: View Artwork Detail**

```bash
# Click on first artwork thumbnail
# Verify:
✓ Page navigates to /artwork/artwork-001
✓ High-resolution image displays at full width
✓ Title, description, metadata (year, medium, dimensions) display
✓ Image loads within 2 seconds (on 3G throttle)
✓ Back button returns to gallery

# Test on mobile (< 640px)
# Verify:
✓ Image displays full width
✓ Text is readable (no overflow)
✓ Touch-friendly spacing
```

**Step 5: Test Accessibility**

```bash
# Keyboard-only navigation:
✓ Tab through gallery: focus visible on each card
✓ Enter/Space to open artwork detail
✓ Back button keyboard accessible

# Screen reader (NVDA, VoiceOver):
✓ Artwork title announced on focus
✓ Image alt text announces artwork name and medium
✓ Category filter labeled correctly
✓ Navigation labeled and announced
```

---

## Scenario 2: Admin Upload Flow (Upload & Publish)

**Goal**: Verify admin can upload artwork and manage collection without technical knowledge.

**Duration**: 10 minutes

### Setup

1. Prepare test image files:
   - `test-painting.jpg` (3000x2400px, 5MB)
   - `test-photo.jpg` (4000x3000px, 8MB)
   - Corrupt file (rename .jpg to .xyz for error testing)

### Validation Steps

**Step 1: Login to Admin Panel**

```bash
# Navigate to http://localhost:3000/admin
# You should be redirected to /admin/login
# Verify:
✓ Login page displays professionally
✓ Password field is masked (not plain text)

# Enter correct password
# Verify:
✓ Page redirects to /admin dashboard
✓ Session cookie set (httpOnly)
✓ Logout button visible in header
```

**Step 2: Upload New Artwork**

```bash
# Click "Upload New Artwork" button
# Verify:
✓ File upload zone displays with drag-and-drop area
✓ Instructions: "Drag images here or click to browse"

# Drag test-painting.jpg to upload zone
# Verify:
✓ File is accepted visually (border highlight)
✓ Progress indicator shows upload progress
✓ Upload completes within 30 seconds
✓ Success message: "Image uploaded successfully"
✓ Uploaded image displays as preview

# (Alternative) Click to browse and select test-photo.jpg
# Verify:
✓ File picker opens (native OS dialog)
✓ After selection, upload starts automatically
✓ Same completion as drag-and-drop
```

**Step 3: Edit Metadata & Save**

```bash
# After successful upload, metadata form appears
# Verify:
✓ Form fields visible: Title, Description, Category, Year, Dimensions, Medium, Price, Featured checkbox
✓ All fields empty except category (pre-selected)

# Fill in metadata:
- Title: "Sunset Over Mountains"
- Description: "A serene landscape capturing warm hues of sunset"
- Category: "Paintings" (select from dropdown)
- Year: 2024
- Dimensions: "24x36 (inches)"
- Medium: "Oil on canvas"
- Price: 1500
- Featured: checked

# Verify:
✓ Form validates in real-time (no red error messages)
✓ Save button enabled

# Click Save
# Verify:
✓ Loading spinner shows during submission
✓ Success notification: "Artwork saved successfully"
✓ Form clears (ready for next artwork)
```

**Step 4: Verify Artwork Appears in Gallery**

```bash
# Navigate to public gallery (/api/artworks or homepage)
# Verify:
✓ New artwork appears in gallery grid
✓ Correct thumbnail displays
✓ Clicking artwork shows full details
✓ Metadata (year, dimensions, medium, price) correct

# Check in Sanity dashboard
# Verify:
✓ Document created in artwork collection
✓ Image asset uploaded to Cloudinary
✓ Metadata fields populated
```

**Step 5: Edit Existing Artwork**

```bash
# Go to Collection Manager (admin dashboard)
# Verify:
✓ Table displays all artworks
✓ Columns: Thumbnail, Title, Category, Year, Actions

# Click Edit on an artwork
# Verify:
✓ Metadata editor opens with current values populated
✓ Change title: "Sunset Over Mountains (Updated)"
✓ Change year: 2025

# Click Save
# Verify:
✓ Gallery updates within 5 seconds
✓ Changed title appears on public gallery
```

**Step 6: Error Handling**

```bash
# Test upload with file too large (>50MB)
# Verify:
✓ Error message: "File exceeds 50MB limit"
✓ Upload rejected

# Test upload with unsupported format (the .xyz file)
# Verify:
✓ Error message: "Unsupported file format. Accepted: JPG, PNG, WebP"
✓ Upload rejected

# Test metadata save with missing title
# Verify:
✓ Validation error: "Title is required"
✓ Save button disabled
```

---

## Scenario 3: Performance Validation

**Goal**: Verify performance meets constitutional requirements (3s load, 60fps, <500KB bundle).

**Duration**: 10 minutes

### Setup

1. Configure browser for testing:
   - Open DevTools (F12)
   - Network tab: Set throttle to "Slow 3G"
   - Performance tab ready for recording

2. Populate test data:
   - 50 artworks in Sanity
   - 5 categories
   - Mixed image sizes (2-8MB originals)

### Validation Steps

**Step 1: Measure Page Load Time**

```bash
# Clear cache (DevTools > Network > Disable cache)
# Throttle to 3G (DevTools > Network tab)
# Reload homepage

# Measure from DevTools Performance tab:
✓ First Contentful Paint (FCP): < 2s
✓ Largest Contentful Paint (LCP): < 3s
✓ Time to Interactive (TTI): < 5s
✓ Cumulative Layout Shift (CLS): < 0.1

# Record performance and note metrics
```

**Step 2: Measure Scrolling Performance**

```bash
# DevTools Performance tab > Start recording
# Scroll gallery smoothly from top to bottom (50 artworks)
# Stop recording

# Analyze results:
✓ Frame rate: 60fps (no dropped frames)
✓ No janky animations or delays
✓ Images load smoothly without blocking scrolling
✓ Memory usage stays < 150MB
```

**Step 3: Check Bundle Size**

```bash
# Build for production: npm run build
# Check build output:
✓ Total bundle < 500KB gzipped for public pages
✓ Admin bundle < 700KB (acceptable for protected routes)

# Run bundle analyzer:
npm run analyze

# Verify:
✓ No unused dependencies
✓ Largest dependencies: React, Next.js, TailwindCSS
✓ Components lazy-loaded for admin routes
```

**Step 4: Network Requests**

```bash
# DevTools Network tab, normal throttle (no artificial limit)
# Load gallery page and scroll

# Verify:
✓ HTML: < 50KB
✓ CSS: < 100KB (all pages combined)
✓ JavaScript: < 300KB (public pages)
✓ Images optimized: Average < 200KB per image (Cloudinary auto-format)
✓ Total assets: < 1MB for full page load

# Check Cache headers:
✓ Static assets: Cache-Control: max-age=31536000 (1 year)
✓ HTML pages: Cache-Control: max-age=3600 (ISR revalidation)
✓ API responses: Cache-Control: max-age=300 (5 min)
```

**Step 5: Responsive Image Delivery**

```bash
# Use DevTools to simulate different devices

# Mobile (375x667):
# Verify image srcset delivered:
✓ Images resized to ~400px width
✓ File size: < 100KB per image

# Desktop (1920x1080):
# Verify:
✓ Images scaled to full width (~1200px)
✓ File size: < 300KB per image
✓ High quality maintained (no visible compression artifacts)

# Check Cloudinary URLs generated:
✓ Format negotiation: ?f=auto (delivers WebP/AVIF if supported)
✓ Quality: ?q=auto (auto-optimizes compression level)
✓ Responsive width: ?w=400,800,1200 (different breakpoints)
```

---

## Scenario 4: Accessibility Validation

**Goal**: Verify WCAG 2.1 AA compliance.

**Duration**: 10 minutes

### Validation Steps

**Step 1: Keyboard Navigation**

```bash
# Start from homepage, disable mouse/touchpad
# Navigate using only Tab key

# Verify:
✓ Focus visible on all interactive elements (buttons, links, inputs)
✓ Focus order logical (top-to-bottom, left-to-right)
✓ No keyboard traps (can always Tab away)
✓ Gallery cards focusable, Enter to open detail
✓ Category filter focusable, arrow keys to change selection
✓ Skip navigation link functional (Skip to main content)

# Admin panel:
✓ Tab through form fields
✓ Space/Enter to submit form
✓ Escape to close modals
```

**Step 2: Screen Reader Testing**

```bash
# Use NVDA (Windows) or VoiceOver (macOS)
# Listen to page announcement

# Homepage:
✓ "Heading level 1: Artist Portfolio"
✓ "Hero section image: Featured artwork showing..."
✓ "Navigation: Paintings, Photography, Crafts" (landmarks)
✓ "Gallery: 3 items in list"
✓ Each artwork: "Image: [title], button to view details"

# Artwork detail page:
✓ "Heading: Sunset Over Mountains"
✓ "Image alt text: Sunset Over Mountains, oil on canvas painting"
✓ "Description: [full description]"
✓ "Metadata: Year 2024, Dimensions 24x36 inches"

# Admin upload:
✓ "File upload field: Drag images or click to browse"
✓ "Form field labels announced"
✓ Error messages announced immediately
```

**Step 3: Color Contrast Verification**

```bash
# Use axe DevTools extension or WebAIM contrast checker
# Check all text elements

# Verify ratios:
✓ Body text (gray #666 on white): 4.5:1 or higher
✓ Buttons (white on dark blue): 7:1 or higher
✓ Links (blue #0066CC): 5:1 or higher
✓ Disabled elements: May be lower but tested acceptable
✓ Focus indicators: Minimum 3:1 contrast

# Test with color blind simulator:
✓ Deuteranopia (red-green blind): Still distinguishable
✓ Protanopia: Still distinguishable
✓ Tritanopia: Still distinguishable
```

**Step 4: Automated Accessibility Audit**

```bash
# Run axe-core tests:
npm run test:a11y

# Verify:
✓ All tests pass
✓ No violations (required)
✓ No warnings (review for context)

# Run Lighthouse accessibility audit:
DevTools > Lighthouse > Accessibility > Run audit

# Verify:
✓ Score: 90+ (passing)
✓ Critical accessibility issues: None
```

---

## Success Criteria Summary

✅ All 4 scenarios pass completely  
✅ Gallery loads < 3s on 3G  
✅ Scrolling maintains 60fps with 50+ images  
✅ Bundle size < 500KB gzipped  
✅ Keyboard navigation fully functional  
✅ Screen reader announcements clear and accurate  
✅ Color contrast >4.5:1 for all text  
✅ No Lighthouse a11y warnings  
✅ Admin upload and metadata editing intuitive (< 5 min learning curve)  
✅ Artworks visible in gallery within 5s of admin save  

**Feature is ready for implementation when all criteria pass.**
