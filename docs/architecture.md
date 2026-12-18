# Initial architecture

## Main components

1. **Library data** — portable card files stored in the repository.
2. **Telegram bot** — receives requests and publishes approved cards.
3. **Configuration** — category definitions and a mapping from categories to Telegram forum topics.
4. **Hosting** — runs the bot or webhook without requiring the user's computer to stay on.

## Data flow (planned)

User request → category identification → card drafting or retrieval → review → Telegram topic publication.

## Important boundaries

- The library card is the source of truth; Telegram is the browsing and interaction surface.
- A visual style must not prescribe a specific person's identity.
- A creative concept may be combined with multiple visual styles.
- Topic IDs and credentials are configuration, not content.
- The first implementation should remain simple and inexpensive to operate.

## Open decisions

- Final card schema and validation.
- Telegram update mode (webhook or polling).
- Hosting provider and free-tier suitability.
- Approval interaction inside Telegram.
