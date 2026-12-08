A Space Invaders game made in Python with Pygame for the COM4008 Programming Concepts module at Bucks New University.

<img width="750" alt="11-full-game" src="https://github.com/user-attachments/assets/efbaed83-c93d-49da-897a-083a69ff4f68" />

## The team

Each of us built one part of the brief on our own branch, linked to our own GitHub Issue, with our own tests and Wiki page.

| Name | Part | Issue | Branch | Wiki page |
|---|---|---|---|---|
| Konstantin | Aliens – fleet, movement, random firing, speed up | #1 | `aliens` | [Aliens](https://github.com/kallenstr04/com4008/wiki/Aliens) |
| Adrian | Player – movement, shooting, lives, respawn | #2 | `player` | [Player](https://github.com/kallenstr04/com4008/wiki/Player) |
| Kallen | Barriers – 4 barriers that get chipped away | #3 | `Barriers` | [Barriers](https://github.com/kallenstr04/com4008/wiki/Kallen-%E2%80%90-Barriers) |
| Matei | Scoreboard and power-ups | #4 | `scoreboard` | [Scoreboard and Power-ups](https://github.com/kallenstr04/com4008/wiki/Scoreboard-and-Powerups) |

## How to run it

```
git clone https://github.com/kallenstr04/com4008.git
cd com4008
python -m pip install pygame pytest
python main.py
```

**Controls:** ← → or A / D to move · Space to shoot · R to play again after the game ends

**Run the tests:** `python -m pytest -v`

## The game

- 55 aliens (squid 30 points, crab 20, octopus 10) move side to side, drop at the edges, fire at random and speed up as they're shot
- the player moves, shoots with a short delay between shots, has 3 lives and flashes after respawning
- 4 barriers get chipped away by both the player's and the aliens' bullets
- the score shows in the top left, and falling power-ups give an extra life
- the game ends when the player runs out of lives, the aliens reach the player, or every alien is shot

## How we worked

- **Issues:** one Issue per part (#1–#4), assigned to the person doing it
- **Branches:** everyone worked on their own branch so we couldn't break each other's code
- **Commits:** small commits with the Issue number at the end (e.g. `add AlienBullet class #1`)
- **Joining it together:** we each had our own `main.py` to test our part, so merging gave conflicts in `main.py`. We agreed to use the aliens `main.py` as the game file and moved the other parts into it. All four branches got merged into a `game` branch first, the full game was built and tested there, then it went into `main` with one pull request ([PR #5](https://github.com/kallenstr04/com4008/pull/5)), which was reviewed and approved by two of the team and closed all four Issues.

<img width="750" alt="08-merge-history" src="https://github.com/user-attachments/assets/1ae0eee8-1bc0-4fc7-a515-e019e9935933" />

<img width="750" alt="09-pull-request-merged" src="https://github.com/user-attachments/assets/2d09256f-14bd-4c86-b12b-cf3781be1784" />

## Testing

Every part has its own tests in the `tests` folder, with normal, boundary and failure cases. The details are on each person's page.

| File | Part | Tests |
|---|---|---|
| `test_aliens.py` | Aliens | 12 |
| `test_player.py` | Player | 22 |
| `test_barriers.py` | Barriers | 4 |
| `test_scoreboard.py` | Scoreboard | 5 |
| `test_powerups.py` | Power-ups | 5 |
| **Total** | | **48 passed** |

<img width="750" alt="12-all-48-tests-pass" src="https://github.com/user-attachments/assets/5e303db0-0534-4598-89dd-64d5cb20f9d0" />
