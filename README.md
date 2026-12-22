# Recipe API

A REST API for structured access to **25,000+ recipes** with USDA-backed nutrition data. No attribution required.

## Why Recipe API?

- **Comprehensive Data**: Full recipes with ingredients, step-by-step instructions, nutrition facts, equipment lists, and chef notes
- **USDA-backed Nutrition**: 32 nutrients per serving, calculated from USDA FoodData Central data
- **No Attribution**: Use recipes in your app without crediting the source
- **Caching Rights by Plan**: From 24-hour local caching on Developer to a persistent application cache on Scale. Caching does not transfer ownership of the data ([terms](https://recipe-api.com/terms?utm_source=github&utm_medium=readme&utm_campaign=start-here))
- **Developer-Friendly**: Clean REST endpoints, consistent JSON responses, a typed JavaScript/TypeScript SDK

## Quick Links

| Resource | URL |
|----------|-----|
| Sign Up (free, no card) | https://recipe-api.com/signup?utm_source=github&utm_medium=readme&utm_campaign=start-here |
| Plans & Limits | https://recipe-api.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=start-here |
| Dashboard | https://recipe-api.com/keys?utm_source=github&utm_medium=readme&utm_campaign=start-here |
| API Documentation | https://recipe-api.com/docs?utm_source=github&utm_medium=readme&utm_campaign=start-here |
| OpenAPI Spec | https://recipe-api.com/openapi.json |
| Claude / MCP Connector | https://recipe-api.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=start-here |
| Guides & Tutorials | https://recipe-api.com/guides?utm_source=github&utm_medium=readme&utm_campaign=start-here |

## Getting Started

### 1. Get an API Key

Sign up at [recipe-api.com](https://recipe-api.com/signup?utm_source=github&utm_medium=readme&utm_campaign=start-here) to get your free API key. Keys use the format `rapi_<48 hex characters>`.

### 2. Choose Your Language

Pick the official SDK or a starter kit for your preferred language:

| Language | Repository | Description |
|----------|------------|-------------|
| **JavaScript/TypeScript SDK** | [javascript-sdk](https://github.com/recipe-api/javascript-sdk) | **Official SDK** — zero dependencies, full types, automatic retry/backoff. Installs from GitHub; not published to npm |
| TypeScript | [recipe-api-typescript](https://github.com/recipe-api/recipe-api-typescript) | Minimal Node.js starter with full type definitions |
| Python | [recipe-api-python](https://github.com/recipe-api/recipe-api-python) | Python 3 starter with requests library |
| Go | [recipe-api-golang](https://github.com/recipe-api/recipe-api-golang) | Go starter with typed structs |

### Or skip the code entirely — use it inside Claude

Recipe API ships an official [MCP connector](https://recipe-api.com/mcp?utm_source=github&utm_medium=readme&utm_campaign=start-here). Add `https://recipe-api.com/api/mcp` as a custom connector in Claude and authorize with OAuth (an API key is minted automatically) — then ask for recipes in natural language: search, filters, full recipes, and AI generation, no integration required.

Pair it with the free [Claude skills](https://recipe-api.com/skills?utm_source=github&utm_medium=readme&utm_campaign=start-here) — weekly meal planning, pantry cooking, macro coaching, dinner-party hosting — or grab everything at once in Claude Code: `/plugin marketplace add recipe-api/claude-skills`.

### 3. Make Your First Request

Search the catalogue with your key (each successful call uses 1 request):

```bash
curl -H "X-API-Key: rapi_your_key_here" \
  "https://recipe-api.com/api/v1/recipes?q=chicken"
```

Or check the service health (no key needed):

```bash
curl https://recipe-api.com/health
```

## API Overview

### Base URL

```
https://recipe-api.com
```

### Authentication

Pass your API key in the `X-API-Key` header:

```bash
curl -H "X-API-Key: rapi_your_key_here" \
  https://recipe-api.com/api/v1/recipes
```

### Endpoints

#### Public (No Authentication)

| Endpoint | Description |
|----------|-------------|
| `GET /health` | Service health check |

#### Discovery (Auth Required, 1 Request)

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/recipes` | Search and browse recipes (paginated) |
| `GET /api/v1/categories` | List recipe categories |
| `GET /api/v1/cuisines` | List available cuisines |
| `GET /api/v1/dietary-flags` | List dietary filters |
| `GET /api/v1/ingredient-categories` | List ingredient categories |
| `GET /api/v1/ingredients` | Search and browse 10,000+ ingredients |

#### Details (Auth Required, 1 Request)

| Endpoint | Description |
|----------|-------------|
| `GET /api/v1/recipes/:id` | Get full recipe by UUID |
| `GET /api/v1/ingredients/:id` | Get an ingredient with its nutrition per 100 g |

#### Generation (Auth Required, Separate Allowance)

| Endpoint | Description |
|----------|-------------|
| `POST /api/v1/generate` | Generate a recipe with nutrition |
| `POST /api/v1/image-generate` | Generate a food image from a recipe (needs image credits, sold to paid plans) |

### Search & Filtering

The `/api/v1/recipes` endpoint supports powerful filtering:

```bash
# Search by keyword
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/recipes?q=chicken+parmesan"

# Filter by cuisine and difficulty
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/recipes?cuisine=Italian&difficulty=Intermediate"

# Filter by nutrition
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/recipes?max_calories=500&min_protein=20"

# Combine multiple dietary flags
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/recipes?dietary=Vegetarian,Gluten-Free"
```

#### Available Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Full-text search query |
| `category` | string | Filter by category (e.g., "Breakfast", "Dinner") |
| `cuisine` | string | Filter by cuisine (e.g., "Italian", "Mexican") |
| `difficulty` | string | Filter by difficulty: Easy, Intermediate, Advanced, Professional |
| `dietary` | string | Comma-separated dietary flags (e.g., "Vegetarian,Dairy-Free") |
| `min_calories` | number | Minimum calories per serving |
| `max_calories` | number | Maximum calories per serving |
| `min_protein` | number | Minimum protein (grams) per serving |
| `max_protein` | number | Maximum protein (grams) per serving |
| `min_carbs` | number | Minimum carbohydrates (grams) per serving |
| `max_carbs` | number | Maximum carbohydrates (grams) per serving |
| `min_fat` | number | Minimum fat (grams) per serving |
| `max_fat` | number | Maximum fat (grams) per serving |
| `ingredients` | string | Comma-separated ingredient UUIDs (returns recipes containing ALL specified ingredients) |
| `page` | number | Page number (default: 1) |
| `per_page` | number | Results per page (default: 20, max: 100) |

Paging stops at 500 recipes per search. Add filters to reach other results.

### Ingredients Search

The `/api/v1/ingredients` endpoint lets you browse the ingredient database:

```bash
# Search ingredients by name
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/ingredients?q=chicken"

# Filter by category
curl -H "X-API-Key: $API_KEY" \
  "https://recipe-api.com/api/v1/ingredients?category=Vegetables"
```

#### Ingredients Query Parameters

| Parameter | Type | Description |
|-----------|------|-------------|
| `q` | string | Search by ingredient name |
| `category` | string | Filter by ingredient category |
| `page` | number | Page number (default: 1) |
| `per_page` | number | Results per page (default: 20, max: 100) |

## Understanding Usage

| Action | Cost |
|--------|------|
| Any successful call: browse, search, lists or details | **1 request** |
| Fetch a full recipe | 1 request, and counts towards your unique recipes the first time in a period |
| Generate a recipe | Your generation allowance |
| Failed call (4xx/5xx) | **Free** |

Allowances on paid plans reset each billing period. The free Evaluation allowance is for the lifetime of the account and does not reset. Check your usage in the [dashboard](https://recipe-api.com/keys?utm_source=github&utm_medium=readme&utm_campaign=start-here), in the `usage` object of each response, or in the `X-RecipeAPI-*` response headers.

## Rate Limits

The plans are Evaluation (free), Personal, Developer, Production, Scale and Enterprise. Each has per-minute, daily and billing-period limits, listed with prices at [recipe-api.com/pricing](https://recipe-api.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=start-here).

Over a limit, you'll receive HTTP 429. When waiting will help, such as after the per-minute limit, the response has a `Retry-After` header.

## Error Handling

All errors return JSON with `code` and `message` fields:

```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Daily limit reached (500 requests). Try again tomorrow."
  }
}
```

| HTTP Status | Error Code | Description |
|-------------|------------|-------------|
| 400 | `BAD_REQUEST` | Invalid parameters |
| 401 | `UNAUTHORIZED` | Missing or invalid API key |
| 404 | `NOT_FOUND` | Recipe or resource not found |
| 429 | `RATE_LIMITED` | Per-minute, daily or billing-period request limit reached |
| 429 | `UNIQUE_RECIPE_LIMIT_EXCEEDED` | Unique recipe limit reached |
| 429 | `GENERATE_LIMIT_EXCEEDED` | Generation allowance used up |

## Additional Documentation

- [Plans and Limits](https://recipe-api.com/pricing?utm_source=github&utm_medium=readme&utm_campaign=start-here) - Prices, allowances and caching rights
- [Recipe Schema](https://recipe-api.com/schema?utm_source=github&utm_medium=readme&utm_campaign=start-here) - Recipe data structure and field definitions

## Commercial Use

- **No attribution required** on any plan
- **Commercial and production use** needs the Developer plan or higher. Evaluation is for testing and prototypes, and Personal is for non-commercial use
- **Caching** is allowed for the period your plan states
- Reselling API access or building a competing recipe database or API is prohibited. Bulk extraction and model training need a written agreement
- Full terms at https://recipe-api.com/terms

## Support

- **Email**: paul@recipe-api.com
- **GitHub**: https://github.com/recipe-api
- **Documentation**: https://recipe-api.com/docs?utm_source=github&utm_medium=readme&utm_campaign=start-here

---

Built for developers who need reliable recipe data without the hassle.
