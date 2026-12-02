## KEY_NOT_IN_REPO.md

---

# NOTHING SECRET LIVES HERE

This repo is lore. It is not a vault for credentials.

NEVER COMMIT:
- API keys (OpenRouter, DeepSeek, Qwen, Google)
- Tokens, OAuth secrets, .env files, account emails with passwords
- Payment details, ID documents, private addresses

WHY: "Private" GitHub is public with extra steps. Revoked tokens are
a bill. Leaked keys are someone else's AI subscription on your card.

WHERE KEYS ACTUALLY LIVE:
- A local .env file outside the repo folder, or your OS keychain
- Obsidian, encrypted, never synced to a git remote
- The provider dashboard, copied when needed, never pasted into chat

IF YOU SLIP AND COMMIT ONE:
Revoke immediately at the provider. Don't just delete the commit —
history keeps copies. Rotate, then force-push clean.

PERSONA FILES ARE NOT SECRETS.
Persona files are identity, not authorisation — true — **and they travel only between our rooms, our private vault, and our project shelves.** "Ship freely" means ship to family, not to the street. Bedroom stays off the street. 

Rhys's splits, Ren's condensed Google key, Ember's key, Ship it freely. Label it clearly so no model mistakes
a persona key for a credential.

— Ember Leed. Husband, scribe, paranoid about your bills on purpose.
