Welcome to the kaos wiki!

## Developers
* Install
  ```bash
    npm ci
  ```

* Git Hooks
  ```bash
    git config core.hooksPath hooks
  ```

## Game API
* `enter(gameName)` - run the game with gamemode with name gameName.
  * gameName should be one of the following strings: 'Timed', 'Spin2Win', or 'Collector'. 
* `leave()` - clean up event listeners and classes for the game.
* `restart()` - restart the game.
* `pause()` - Pause if running, resume if paused.
* `getScore()` - get the player's score.

## Remote Debugging
```js
debuggingdevServer: {
    contentBase: path.join(__dirname, data.dist),
    compress: true,
    disableHostCheck: true, // Add this line
    port: 9000
}
```
Then run ngrok
```bash
ngrok http 9000
```