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
- **FF Zone mode:** press Start FF Zone and the page jumps between games to follow your players, like RedZone: a red-zone trip by a team with your starters comes first, then a play one of your starters just made elsewhere (replayed on the field), then drives with your starters. It waits 30 seconds between switches unless a red-zone trip comes up, remembers the setting, and turns off when you pick a game yourself.
- **Fantasy pop-ups:** when one of your players is in a play, a card pops up with the play and its points. You can turn it off in the Fantasy card.
- **Drive summaries:** the play by play is grouped into drives (for example "BAL · Touchdown · 6 plays, 74 yards, 2:55"). Finished drives fold up; tap one to see its plays. The drive in progress is counted only from plays already shown.
- **Mobile layout:** Settings → Layout: Auto (mobile on phones), Desktop or Mobile. The mobile layout has a sticky scoreboard, a bottom tab bar (Game, Plays, Fantasy, Stats) and the game controls behind a Settings button.
- **Matchup dashboard:** your projected final score, your chance to win the matchup, how many starters each side has left to play, and each starter's Sleeper projection, with Booming/Busting tags.
- **Install as an app:** on Android or desktop Chrome, use Install app in Settings; on iPhone, tap Share → Add to Home Screen. It opens full screen like an app.
- **Lineup check:** warns when a starter is out, doubtful, on IR, has no game this week or a slot is empty, and tags injured players (Q, D, OUT, IR).
- **Opponent threats:** your opponent's plays show in the FF Zone (Opponent tab), their big plays pop up, and FF Zone mode also jumps to their red-zone trips. It can be turned off in the Fantasy card.
- **Alerts:** an optional sound for your starters' touchdowns and turnovers, and notifications while the page is open in the background.
- **Full names:** player stats and leaders use full names ("Joe Burrow", not "J.Burrow").
- **League tab:** standings as a playoff picture (seeds 1–7, then the hunt) or by division, with clinch markers and ESPN FPI odds to make the playoffs, win the division and win the Super Bowl.
- **Team pages:** tap a team in the standings, or a team badge on the scoreboard, for its record, playoff odds, projected record, full schedule with results (tap a game to open it) and season stats with league ranks.
- **Call the play:** before each snap, guess run, pass, punt or field goal, and keep score of how many you get right.

Live data comes from ESPN's public play-by-play feed, read straight from the browser every 20 seconds. The page follows the current NFL week, and earlier weeks can be picked from the Week menu. A few recent finished games are saved in the page so it still works with no connection.

Ball paths are drawn from each play's description (direction, depth and yards gained), not from player tracking data.

## Hosting

`index.html` is the whole site. It is published with GitHub Pages from the `main` branch.
