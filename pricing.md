# Recipe API Pricing

Prices, limits and caching rights are kept current at
[recipe-api.com/pricing](https://recipe-api.com/pricing). If this page and the site differ, the site is right.
The [terms](https://recipe-api.com/terms) apply to every plan.

## Plans at a Glance

| | Evaluation | Personal | Developer | Production | Scale |
|---|---|---|---|---|---|
| **Price** | Free | US$9/mo | US$29/mo | US$99/mo | US$299/mo |
| **Requests / month** | 50 lifetime | 5,000 | 15,000 | 60,000 | 300,000 |
| **Requests / day** | 50 lifetime | 200 | 500 | 2,000 | 10,000 |
| **Requests / minute** | 60 | 60 | 60 | 60 | 300 |
| **Unique recipes / month** | 50 lifetime | 100 | 250 | 1,000 | 5,000 |
| **Generations / day** | 1 lifetime | 5 | 10 | 25 | 50 |
| **Generations / month** | 1 lifetime | 50 | 150 | 500 | 1,200 |
| **Caching** | None | None | 24 hours, local | 7 days, local | Persistent, for use in your app |
| **Commercial use** | No | No | Yes | Yes | Yes |
| **Card required** | No | Yes | Yes | Yes | Yes |

No plan requires attribution. For Enterprise limits and terms, [contact us](https://recipe-api.com/contact).

## What Counts as Usage

- **Requests:** every successful call uses one request: lists, search, filters and full recipes alike. Failed calls are free.
- **Unique recipes:** the first time you fetch a full recipe in a period, it counts towards your unique recipes. Fetching it again uses a request, not another unique recipe.
- **Generations:** `POST /api/v1/generate` has its own daily and monthly allowance.
- **Images:** `POST /api/v1/image-generate` uses image credits, an add-on for Developer and higher plans.

The Evaluation allowance is for the lifetime of the account and does not reset. Paid allowances reset each billing period.

## Data Rights

Caching rights let you keep full responses for the period your plan states. They do not transfer ownership of the data.
Extracting the catalogue, redistributing it or training models on it needs a separate agreement.

## Getting Started

1. Sign up at [recipe-api.com/signup](https://recipe-api.com/signup). No card is needed.
2. Try the API with the Evaluation allowance.
3. Choose a plan at [recipe-api.com/pricing](https://recipe-api.com/pricing) when you need more.
