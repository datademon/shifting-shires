# Shifting Shires

A browser board game about a sliding-tile maze and claimed roads. Push tiles to reshape the land, walk your wanderer along connected roads, and plant banners to claim road networks that score when they're sealed.

It runs as one self-contained file, `index.html`. Open it in a browser to play. You don't need to build or install anything.

## Players

2–4 players. Set each seat to Human or Computer, and choose 6–18 rounds.

## A turn

1. **Shift.** Rotate the spare tile, then push it in from one of the 12 edge arrows (rows and columns 2, 4 and 6 slide). The tile at the far end drops out and becomes the next spare. You can't push straight back from the opposite side of the previous push. Tiles with a dashed border are fixed.
2. **Walk.** Move your wanderer to any tile connected to yours by road, or stay put. A wanderer pushed off the edge reappears on the tile that was just pushed in.
3. **Claim.** Plant one of your 5 banners on the tile you're standing on, if it doesn't already have one. A banner pushed off the board goes back to its owner without scoring.

## Scoring

- **Sealed network:** a network is sealed when every road end meets another road or runs into the outer wall. Keeps (dead ends) are the easiest way to cap one. The player with the most banners on it scores **2 per tile + 3 per shrine**, and those banners go back to their owners. If players tie for most banners, each of them scores.
- **End of game:** each unsealed network with banners pays its majority holder **1 per 2 tiles + 1 per shrine**.

## Controls

- Click an arrow to push the spare tile in, then click a highlighted tile to move there.
- **R** rotates the spare tile (**Shift+R** rotates it the other way), **B** plants a banner, and **Enter** ends your turn.
- Point at any tile to see its road network: how many tiles and shrines it has, its open ends, whose banners are on it, and what it's worth.
