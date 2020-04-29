Welcome to the kaos wiki!

Enable the git hooks
```bash
    git config core.hooksPath hooks
```

## Game API
* `enter(gamemode)` - run the game with gamemode.
* `leave()` - clean up event listeners and classes for the game.
* `restart()` - restart the game.
* `pause()` - Pause if running, resume if paused.
* `getScore()` - property to access the player's score.