# FiberQuest Games Database

Central repository for FiberQuest tournament games metadata, images, and validators.

## Structure

- `games-db.json` — Master games database (curated, synced to all users)
- `images/` — Game artwork (covers, screenshots, thumbnails)
- `validators/` — Game-specific validators (detects cheating)

## MVP Games (Hackathon)

1. **Pokémon Fire Red** (GBA) — Speedrun
2. **Mortal Kombat II** (SNES) — 1v1 Fighting
3. **Mario Kart 64** (N64) — Racing

## Adding a Game

1. Update `games-db.json` with metadata
2. Add cover image to `images/covers/{game-id}.jpg`
3. Add screenshot to `images/screenshots/{game-id}-shot.jpg`
4. Create validator: `validators/{game-id}-validator.js`
5. Test on FiberQuest
6. Merge to main

## Integration

FiberQuest daemon syncs this repo on startup:
```bash
git clone https://github.com/toastmanAu/fiberquest-games-db.git ~/.fiberquest/games-db-repo
```

Users get new games automatically on next launch.

## License

MIT
