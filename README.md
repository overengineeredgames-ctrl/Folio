# Folio

Folio is an Over Engineered Games marketplace concept: a storefront for players and a developer portal for publishing games.

## Demo status

This repository currently contains a static front-end prototype.

- Browse and search sample games.
- Filter by genre and free games.
- Open game details.
- Simulate adding a game to a local library.
- Create demo game listings in the developer portal.
- Choose a platform and price for a demo listing.
- View an illustrative 20% marketplace commission.

## Important limitations

This is not a production marketplace. Listings and the demo library are stored in the visitor's browser using local storage. There are no real accounts, file uploads, purchases, payouts, or payment processing. Do not enter payment information.

## GitHub Pages

In the repository's **Settings → Pages**, choose **Deploy from a branch**, select **main** and **/(root)**, then save. The site should be available at:

https://overengineeredgames-ctrl.github.io/Folio/

## Planned development

1. Refine the storefront and developer portal.
2. Design secure accounts and a shared database.
3. Add genuine game-file upload and distribution infrastructure.
4. Implement purchase records, refunds, moderation, and developer verification.
5. Integrate a supported marketplace payment provider such as Stripe Connect after the backend and legal/payment-account arrangements are ready.
