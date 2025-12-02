# Football Imposter Game

A simple responsive web-based game built using **HTML, CSS, and
JavaScript**.\
Players secretly receive roles: either the real football player or the
imposter.

## Game Features

-   Supports **any number of players \> 2**
-   Two game modes:
    -   **Imposter:** One random player receives "Imposter"
    -   **Close Player:** One random player receives a *different*
        footballer
-   Includes **100 football players** (popular, difficult, and Algerian
    players)
-   Designed to be **mobile responsive**
-   Smooth flow:
    1.  Input number of players
    2.  Select game mode
    3.  Start game
    4.  Each player reveals their result individually
    5.  "Next Player" hides the info
    6.  A "Start New Game" button appears at the end
-   Imposter is randomly selected each game

## How It Works

### 1. Set up the game

Player count + mode are given in UI inputs.

### 2. Random assignments

-   The game selects:
    -   One **random imposter index**
    -   One **random football player** as the real assigned player
    -   One **fake player** (different from the real one)

### 3. Reveal sequence

Each player clicks **"Show result"** → sees their role → clicks **"Next
Player"**.

### 4. Game reset

When all players finish, a "Start New Game" button reloads the page.

------------------------------------------------------------------------

Enjoy the game! ⚽
