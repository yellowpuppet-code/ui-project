# Data Model: Artist Portfolio Web Application

**Created**: 2026-06-17  
**Plan Reference**: [plan.md](plan.md)  
**Storage**: Sanity v3 CMS

---

## Entity: Artwork

**Sanity Schema Name**: `artwork`

**Purpose**: Represents a single piece of art in the collection.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `_id` | string | Yes | Auto-generated unique identifier |
| `title` | string | Yes | Artwork title (e.g., "Sunset Over Mountains") |
| `description` | text | No | Rich text description of the piece, artist's notes, inspiration |
| `image` | asset | Yes | Primary image file stored in Cloudinary via Sanity asset pipeline |
| `imagePublicId` | string | Yes | Cloudinary public ID for transformation requests (stored for reference) |
| `category` | reference | Yes | Reference to Category document (many-to-one) |
| `year` | number | No | Year created (YYYY format, e.g., 2024) |
| `dimensions` | string | No | Artwork dimensions (format: "WxH (unit)", e.g., "24x36 (inches)" or "60x90 (cm)") |
| `medium` | string | No | Medium used (e.g., "Oil on canvas", "Watercolor", "Photography") |
| `price` | number | No | Optional selling price (optional for portfolio without commerce) |
| `isFeatured` | boolean | No | Boolean flag to highlight on homepage (default: false) |
| `createdAt` | datetime | Yes | Timestamp when artwork was added (auto-set by Sanity) |
| `updatedAt` | datetime | Yes | Timestamp of last modification (auto-updated by Sanity) |

### Relationships

- **Belongs to**: One Category (via `category` reference field)
- **Owned by**: One Artist (implicit; single artist portfolio)

### Validation Rules

- `title`: Non-empty string, max 200 characters
- `image`: Required, must be image file (JPG, PNG, WebP)
- `category`: Required reference to existing Category document
- `dimensions`: If provided, must match pattern "NxN (unit)"
- `year`: If provided, must be valid year (1800-2100)
- `price`: If provided, must be positive number

### Example

```json
{
  "_id": "artwork-001",
  "_type": "artwork",
  "title": "Mountain Landscape",
  "description": "A serene painting of mountains at sunrise with warm orange and pink hues reflecting off a calm lake.",
  "image": { "_type": "image", "asset": { "_ref": "image-abc123" } },
  "imagePublicId": "artist-portfolio/mountain-landscape-001",
  "category": { "_type": "reference", "_ref": "category-paintings" },
  "year": 2024,
  "dimensions": "24x36 (inches)",
  "medium": "Oil on canvas",
  "price": 1500,
  "isFeatured": true,
  "createdAt": "2026-06-17T00:00:00Z",
  "updatedAt": "2026-06-17T00:00:00Z"
}
```

---

## Entity: Category

**Sanity Schema Name**: `category`

**Purpose**: Represents an artwork collection or medium type.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `_id` | string | Yes | Auto-generated unique identifier |
| `name` | string | Yes | Category name (e.g., "Paintings", "Photography", "Crafts") |
| `slug` | string | Yes | URL-friendly slug auto-generated from name (e.g., "paintings") |
| `description` | text | No | Description of this category or medium |
| `displayOrder` | number | Yes | Sort order for display (e.g., 1, 2, 3) |
| `thumbnailUrl` | string | No | Featured image for category preview (derived from first artwork or uploaded separately) |
| `artworkCount` | number | No | Denormalized count of artworks in category (updated on artwork changes) |

### Relationships

- **Has many**: Artworks (one category can contain multiple artwork documents)

### Validation Rules

- `name`: Non-empty string, max 100 characters, must be unique
- `slug`: Auto-generated from name; must be URL-safe (lowercase, hyphenated)
- `displayOrder`: Positive integer, should be sequential starting from 1
- `description`: Max 500 characters

### Example

```json
{
  "_id": "category-paintings",
  "_type": "category",
  "name": "Paintings",
  "slug": "paintings",
  "description": "Oil, acrylic, and watercolor paintings featuring landscapes, portraits, and abstract compositions.",
  "displayOrder": 1,
  "artworkCount": 15
}
```

---

## Entity: Artist

**Sanity Schema Name**: `artist`

**Purpose**: Single document storing the portfolio owner's profile information.

### Fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `_id` | string | Yes | Fixed ID: "artist-profile" (singleton pattern) |
| `name` | string | Yes | Artist's full name (e.g., "Jane Smith") |
| `bio` | text | No | Professional biography and artist statement |
| `email` | string | Yes | Contact email (used for admin notifications) |
| `profileImage` | asset | No | Headshot or profile photo |
| `socialLinks` | object | No | Social media links (Instagram, LinkedIn, portfolio URL, etc.) |
| `updatedAt` | datetime | Yes | Last profile update |

### Fields (socialLinks object)

| Field | Type | Description |
|-------|------|-------------|
| `instagram` | string | Instagram profile URL |
| `linkedin` | string | LinkedIn profile URL |
| `website` | string | Personal website or portfolio URL |
| `twitter` | string | Twitter/X profile URL |

### Validation Rules

- `name`: Non-empty string, max 200 characters
- `email`: Valid email format
- `bio`: Max 2000 characters
- `socialLinks.instagram`, `socialLinks.website`: Must be valid URLs if provided
- Single artist profile (singleton document with fixed ID)

### Example

```json
{
  "_id": "artist-profile",
  "_type": "artist",
  "name": "Jane Smith",
  "bio": "Jane is a contemporary visual artist specializing in landscape paintings and nature photography. With over 15 years of experience, her work explores the intersection of natural beauty and human emotion...",
  "email": "jane@example.com",
  "profileImage": { "_type": "image", "asset": { "_ref": "image-xyz789" } },
  "socialLinks": {
    "instagram": "https://instagram.com/janesmith",
    "website": "https://janesmith.com",
    "linkedin": "https://linkedin.com/in/janesmith"
  },
  "updatedAt": "2026-06-17T00:00:00Z"
}
```

---

## Entity: AdminSession

**Storage**: NextAuth.js session table (database or JWT-based)

**Purpose**: Manages authentication state for admin panel access.

### Fields (Session Structure)

| Field | Type | Description |
|-------|------|-------------|
| `sessionToken` | string | Unique session identifier |
| `userId` | string | Reference to artist user ID |
| `expires` | datetime | Expiration timestamp |
| `createdAt` | datetime | Session creation time |

### Example

```json
{
  "sessionToken": "abc123def456ghi789",
  "userId": "artist-profile",
  "expires": "2026-06-24T23:53:39.513Z",
  "createdAt": "2026-06-17T23:53:39.513Z"
}
```

---

## State Transitions

### Artwork Lifecycle

```
[Draft/New] → [Created] → [Updated] → [Featured] or [Archived] → [Deleted]
```

1. **Created**: User uploads image and metadata via admin panel
2. **Updated**: Artist edits description, dimensions, or price
3. **Featured**: Artist marks as featured for homepage carousel
4. **Archived**: Artist soft-deletes (not visible in public gallery, retained in Sanity)
5. **Deleted**: Permanent removal from Sanity (admin action)

### Category Lifecycle

```
[Created] → [Updated] → [Published] → [Archived]
```

1. **Created**: Artist creates new category (e.g., "Sculptures")
2. **Updated**: Category name, description, or displayOrder modified
3. **Published**: Visible in navigation once artworks assigned
4. **Archived**: No longer displayed but historical data retained

---

## Data Integrity Rules

### Constraints

- **Referential integrity**: Every artwork must reference an existing category
- **Uniqueness**: Category names must be unique; artwork titles unique within category (optional)
- **Non-null**: title, image, category required for artwork; name required for category
- **Format**: Dimensions must match pattern "NxN (unit)" if provided

### Business Rules

- A category cannot be deleted if artworks still reference it (soft-delete only)
- Artist profile is singleton (only one artist per portfolio)
- Artwork can only be created by authenticated admin
- Price field is optional (for artists who don't sell online)

---

## Query Patterns

### Public Gallery Queries (GROQ)

```groq
// Get all artworks grouped by category
[*[_type == "artwork"] | order(category._ref)] | group(category._ref)

// Get featured artworks for homepage
*[_type == "artwork" && isFeatured == true] | order(year desc)[0..5]

// Get artworks by category
*[_type == "artwork" && category._ref == $categoryId]

// Search artworks by title or description
*[_type == "artwork" && (title match $query || description match $query)]
```

### Admin Queries

```groq
// Get all artworks with category info
*[_type == "artwork"] {
  ...,
  category->{ name, slug }
}

// Get category with artwork count
*[_type == "category"] {
  ...,
  count: count(*[_type == "artwork" && category._ref == ^._id])
}
```

---

## Migration Path (Future)

- **v1.0**: Single artist, no user accounts
- **v1.1**: Support multiple categories, featured items
- **v2.0**: Multi-artist portfolios (multiple artist profiles)
- **v2.1**: Commission request forms, contact integrations
- **v3.0**: Marketplace features (shopping cart, payments)
