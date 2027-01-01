# Drive Tracker

A live NFL game page that follows real play-by-play as it happens.

- **Animated field:** each play is drawn on the field (runs, passes, kicks, returns, tackles).
- **Catch Me Up:** join a game late, or step away for a few plays, and get a short recap of what you missed.
- **Stats:** team totals (yards, completions, third downs, turnovers, penalties and more) and passing, rushing and receiving leaders, counted from the plays shown so far so replays never spoil the ending.
- **Player stats:** every player on each team, in passing, rushing, receiving, defense, kicking, punting and returns, also counted only from plays shown so far.
- **Scores bar:** every game this week along the top, updated every 30 seconds. Games flash when someone scores; tap one to open it.
- **Win chance chart:** the home team's chance to win over the game so far, with the biggest swings marked. Tap a swing to replay the play.
- **Fantasy (Sleeper):** enter your Sleeper username to see your matchup, your starters' live points and how they're doing in the game you're watching. Plays with your players are tagged in the play by play, and the scores bar shows which games have your starters. Read-only; the username is saved on your device.
- **FF Zone:** once Sleeper is connected, a feed of every play your fantasy players are in, from every game this week, newest first, with what they did and about how many points it was worth under your league's scoring. Filter to big plays, and tap one to open it.
- **Fantasy pop-ups:** when one of your players is in a play, a card pops up with the play and its points. You can turn it off in the Fantasy card.
- **Call the play:** before each snap, guess run, pass, punt or field goal, and keep score of how many you get right.

Live data comes from ESPN's public play-by-play feed, read straight from the browser every 20 seconds. The page follows the current NFL week, and earlier weeks can be picked from the Week menu. A few recent finished games are saved in the page so it still works with no connection.

Ball paths are drawn from each play's description (direction, depth and yards gained), not from player tracking data.

## Hosting

`index.html` is the whole site. It is published with GitHub Pages from the `main` branch.
