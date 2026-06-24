# API Contracts: Artist Portfolio Web Application

**Created**: 2026-06-17  
**Plan Reference**: [plan.md](../plan.md)  
**Data Model**: [data-model.md](../data-model.md)

---

## Public API Routes (Pre-rendered & ISR)

These routes are generated at build time (static) or on-demand (ISR) and served from Vercel's edge network.

### GET /api/artworks

**Purpose**: Retrieve paginated list of all published artworks.

**Query Parameters**:
- `page` (optional, default: 1): Page number for pagination (1-indexed)
- `limit` (optional, default: 12): Items per page
- `category` (optional): Filter by category slug

**Response** (200 OK):

```json
{
  "success": true,
  "data": [
    {
      "id": "artwork-001",
      "title": "Mountain Landscape",
      "category": "paintings",
      "year": 2024,
      "imageUrl": "https://res.cloudinary.com/.../mountain-landscape-001.jpg",
      "imagePublicId": "artist-portfolio/mountain-landscape-001",
      "thumbnailUrl": "https://res.cloudinary.com/.../c_thumb,w_300/mountain-landscape-001.jpg"
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 12,
    "total": 45,
    "pages": 4
  }
}
```

**Cache**: ISR with 3600s revalidation; client-side cache 1 hour

---

### POST /api/admin/login

**Purpose**: Authenticate admin user and create session.

**Request Body**:

```json
{
  "password": "artist-password"
}
```

**Response** (200 OK):

```json
{
  "success": true,
  "session": {
    "sessionToken": "abc123...",
    "expires": "2026-06-24T23:53:39.513Z"
  }
}
```

**Error Response** (401 Unauthorized):

```json
{
  "success": false,
  "error": "Invalid credentials"
}
```

---

### POST /api/admin/upload

**Purpose**: Upload image file to Cloudinary.

**Authentication**: Required (Session cookie)

**Request**: Multipart form data
- `file` (required): Image file (JPG, PNG, WebP, max 50MB)
- `artworkId` (optional): For updating existing artwork

**Response** (200 OK):

```json
{
  "success": true,
  "image": {
    "publicId": "artist-portfolio/mountain-landscape-001",
    "url": "https://res.cloudinary.com/.../mountain-landscape-001.jpg",
    "width": 2400,
    "height": 1800,
    "format": "jpg",
    "bytes": 2456789
  }
}
```

---

### POST /api/admin/artwork

**Purpose**: Create new artwork record in Sanity.

**Authentication**: Required (Session cookie)

**Request Body**:

```json
{
  "title": "Mountain Landscape",
  "description": "A serene painting of mountains...",
  "categoryId": "category-paintings",
  "imagePublicId": "artist-portfolio/mountain-landscape-001",
  "year": 2024,
  "dimensions": "24x36 (inches)",
  "medium": "Oil on canvas",
  "price": 1500,
  "isFeatured": false
}
```

**Response** (201 Created):

```json
{
  "success": true,
  "artwork": {
    "id": "artwork-001",
    "title": "Mountain Landscape",
    "category": "paintings"
  }
}
```

---

### PATCH /api/admin/artwork/[id]

**Purpose**: Update artwork metadata.

**Authentication**: Required (Session cookie)

**Response** (200 OK):

```json
{
  "success": true,
  "artwork": {
    "id": "artwork-001",
    "title": "Mountain Landscape (Updated)"
  }
}
```

---

### GET /api/categories

**Purpose**: Retrieve list of all categories with metadata.

**Response** (200 OK):

```json
{
  "success": true,
  "data": [
    {
      "id": "category-paintings",
      "name": "Paintings",
      "slug": "paintings",
      "description": "Oil, acrylic, and watercolor paintings...",
      "displayOrder": 1,
      "artworkCount": 15
    }
  ]
}
```

---

## Error Handling

### Standard Error Response Format

```json
{
  "success": false,
  "error": "Human-readable error message",
  "code": "ERROR_CODE"
}
```

### HTTP Status Codes

- `200 OK`: Successful GET or PATCH
- `201 Created`: Successful POST
- `400 Bad Request`: Invalid request parameters
- `401 Unauthorized`: Missing or invalid authentication
- `404 Not Found`: Resource not found
- `413 Payload Too Large`: File upload exceeds size limit
- `500 Internal Server Error`: Server error

---

## Security

- All admin routes require valid session (httpOnly cookie)
- CORS enabled for same-origin only
- Image uploads validated for format and size
