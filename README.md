# Drive Tracker

A live NFL game page that follows real play-by-play as it happens.

- **Animated field:** each play is drawn on the field (runs, passes, kicks, returns, tackles).
- **Catch Me Up:** join a game late, or step away for a few plays, and get a short recap of what you missed.
- **Stats:** team totals (yards, completions, third downs, turnovers, penalties and more) and passing, rushing and receiving leaders, counted from the plays shown so far so replays never spoil the ending.
- **Player stats:** every player on each team, in passing, rushing, receiving, defense, kicking, punting and returns, also counted only from plays shown so far.
- **Call the play:** before each snap, guess run, pass, punt or field goal, and keep score of how many you get right.

Live data comes from ESPN's public play-by-play feed, read straight from the browser every 20 seconds. The page follows the current NFL week, and earlier weeks can be picked from the Week menu. A few recent finished games are saved in the page so it still works with no connection.

Ball paths are drawn from each play's description (direction, depth and yards gained), not from player tracking data.

## Hosting

`index.html` is the whole site. It is published with GitHub Pages from the `main` branch.
