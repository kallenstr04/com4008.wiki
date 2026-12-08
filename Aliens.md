**Branch:** `aliens` · **Issue:** #1 · **Files:** `aliens.py`, `tests/test_aliens.py`, `main.py`

**Brief requirement:** "The full invaders array should include the three types of aliens. These should move from side to side, and fire at the player at random. Their speed of movement should increase as the invaders are reduced in number (from being shot)."

## Requirements

I broke the brief down into smaller requirements so I could test each one on its own.

| ID | Requirement | Status |
|---|---|---|
| FR-A1 | The game shall show a fleet of 55 invaders (5 rows of 11) made of three types of alien. | Done |
| FR-A2 | Each type of alien shall be worth different points (squid 30, crab 20, octopus 10). | Done |
| FR-A3 | The invaders shall all move together from side to side. | Done |
| FR-A4 | When the fleet reaches the edge of the screen it shall drop down and change direction. | Done |
| FR-A5 | Invaders shall fire bullets down at the player at random times. | Done |
| FR-A6 | A bullet shall come from the lowest alien in its column, not through other aliens. | Done |
| FR-A7 | The fleet shall speed up each time an invader is shot, up to a max speed. | Done |
| FR-A8 | The game shall not crash when every invader has been shot. | Done |
| NFR-A1 | Speeds shall be in pixels per second so the game runs the same on any computer. | Done |

**Given / When / Then (FR-A4)**
- **Given** the fleet is moving right and the right-most alien is near the edge
- **When** the next move would take it past the edge
- **Then** every alien drops down and the fleet starts moving left

**Given / When / Then (FR-A7)**
- **Given** the fleet started with 55 aliens at speed 30
- **When** 10 aliens have been shot
- **Then** the fleet moves at 30 + 10 × 6 = 90 pixels per second

## Design

<img width="750" alt="01-full-fleet-55-aliens" src="https://github.com/user-attachments/assets/2291a0f0-49fe-4c43-901a-2b8f9602be1d" />

| Part | What it does |
|---|---|
| `make_alien_image(pattern, colour)` | turns a text pattern like `"..XXX.."` into a picture, each X is a 3x3 square |
| `Invader` (Sprite) | one alien with an `image`, `rect` and `points` |
| `create_fleet(row_designs, columns, origin, gap)` | builds the 5 x 11 grid with two loops and returns a sprite Group |
| `AlienBullet` (Sprite) | moves down and `kill()`s itself when it leaves the screen |
| `FleetController` | `update()` moves the fleet and drops it at the edges, `update_speed()` speeds it up, `fire()` picks who shoots |

**Design decisions**
- **One Invader class, not three subclasses.** The squid, crab and octopus only really differ by their picture and points, they all move and shoot the same way, so I just pass the image and points in with `row_designs` (like reading 12.1 does). If one type behaved differently then a subclass would make more sense.
- **Aliens drawn from text patterns**, same sort of idea as Kallen's barrier grid, so I didn't need any image files. All three are 11 x 8 so the columns line up properly.
- **The FleetController is in charge of the direction.** It finds the left-most and right-most alien and makes one decision each frame, so all the aliens turn at the same time. It only looks at the aliens that are still alive, so if you shoot the outside column the fleet goes further before it turns.
- **Elapsed time.** Movement is `speed * elapsed` (pixels per second), same as the lectures and Adrian's player. A rect can only hold whole pixels so I keep the leftover bit of a pixel in `_remainder` and add it on next frame.
- **Random firing.** Every frame there's an `ALIEN_SHOTS_PER_SECOND * elapsed` chance that the fleet fires. It picks a random alien and then swaps it for the lowest alien in that column.
- **Speed up.** `speed = start_speed + aliens_shot × speed_step`, capped at `max_speed` (400) so you can still actually hit the last alien. It just counts how many aliens are left, not who shot them, so it worked the same before and after Adrian's bullets got joined in.

**How my part joins with everyone else's (main.py)**
```python
hits = pygame.sprite.groupcollide(invaders, player_bullets, True, True)  #adrians bullets kill my aliens
for invader in hits:
    scoreboard.alien_shot(invader.points)  #mateis score adds my points
check_barrier_hits(alien_bullets, obstacles)  #my bullets chip kallens barriers
if pygame.sprite.spritecollide(player, alien_bullets, True):  #my bullets hit adrians player
    player.lose_life(now)
```

<img width="750" alt="11-full-game" src="https://github.com/user-attachments/assets/fbe7af92-a4a5-4be6-b044-c269166b8d31" />

## Development log

| Date | Commit | What changed |
|---|---|---|
| 22 Nov | add basic game window | window and game loop |
| 24 Nov | add invader class and import it in main #1 | `Invader` sprite |
| 3 Dec | add make_alien_image / add create_fleet / added tests for create_fleet #1 | the three aliens, the grid, first 2 tests |
| 3 Dec | draw full fleet of 3 alien types #1 | 55 aliens on screen |
| 3–4 Dec | move the fleet side to side / drop fleet down when it hits the edge #1 | `FleetController` |
| 4 Dec | add tests for fleet movement #1 | 4 movement tests |
| 5 Dec | add test click to kill aliens and stop crash on empty fleet #1 | empty fleet fix + failure test |
| 5 Dec | add AlienBullet class / aliens fire bullets at random #1 | shooting |
| 5 Dec | lower alien fire rate after testing #1 | 1.2 shots a second felt like too many, now 0.9 |
| 5 Dec | fire from the lowest alien in each column #1 | no bullets through other aliens |
| 6 Dec | speed fleet up as invaders are shot #1 | `update_speed()`, 12 tests |
| 6 Dec | join barriers, power-ups, lives and game over into main.py #1 | full game, merged into main with PR #5 |

### Problems I ran into

**1. The fleet shot off to the right and got stuck.** When I added the drop I changed the wrong line to `invader.rect.x += self.drop`, so instead of dropping it moved 15 pixels right every frame and got stuck on the edge. I put `x += movement` back and added `rect.y += self.drop` inside the edge check instead.

<img width="750" alt="02-fleet-stuck-on-the-right" src="https://github.com/user-attachments/assets/64e8f7e2-fc32-43a7-8a86-8898216980aa" />

**2. Half a pixel doesn't exist.** I tried moving a rect by 0.5 and it just stayed at 100, because rects only store whole pixels. So at slow speeds the fleet wouldn't move at all, which is why `FleetController` keeps `_remainder`.

<img width="750" alt="03-half-pixel-test" src="https://github.com/user-attachments/assets/ba1a2128-af21-40e0-a1ab-88c83607f88a" />

**3. Crash when every alien is shot.** `min()` and `max()` crash on an empty group. I wrote a failure test for it and then added `if not self.invaders: return`. To make sure the test actually works I commented the fix out and it failed with `ValueError: min() iterable argument is empty`, then I put the fix back.

<img width="750" alt="04-empty-fleet-test-fails" src="https://github.com/user-attachments/assets/35255b35-cb60-45ef-9fa0-ee490fa343f7" />

**4. Too many bullets.** When I played it, 1.2 shots a second felt like way too many so I lowered it to 0.9. It's a constant at the top of main.py so it was just a one number change.

<img width="750" alt="05-too-many-bullets" src="https://github.com/user-attachments/assets/d4265571-7798-4b2c-b0b5-4c3ab1723c47" />

**5. A new feature broke an old test.** After adding the speed up, `test_fleet_still_turns_when_outside_invader_is_shot` failed with `assert 456 == 450`. Killing the outer alien now makes the fleet faster (50 + 6 = 56). The code was fine, the test was just written before the speed up existed, and that test is about turning not speed, so I turned speed up off in it with `speed_step=0`. Good example of the tests catching something straight away.

<img width="750" alt="06-old-test-breaks" src="https://github.com/user-attachments/assets/bd29fa5d-c16a-40fd-b9cb-e18f639ad919" />

**6. Indentation.** I put `def fire` 8 spaces in instead of 4, so Python thought it was inside `update()` and 6 tests failed with `'FleetController' object has no attribute 'fire'`. Lining it up with `def update` fixed it, showed me how much indentation matters in Python.

**7. Merge conflicts when joining the team's work.** We each had our own `main.py` for testing, so merging the player and barriers branches gave `CONFLICT (add/add): Merge conflict in main.py`. As a team we agreed my `main.py` would be the game file, so I kept mine and moved Kallen's barrier spacing into it. We merged everything into a `game` branch first, and only opened the pull request into main once the full game worked and all 48 tests passed.

<img width="750" alt="07-merge-conflict" src="https://github.com/user-attachments/assets/7aa7f03d-4661-48a6-9c0e-051b560192b1" />

<img width="750" alt="08-merge-history" src="https://github.com/user-attachments/assets/f1a4cae0-17aa-48c0-8a4f-7c7ba3cb21d7" />

<img width="750" alt="09-pull-request-merged" src="https://github.com/user-attachments/assets/081d245f-099c-4bfa-a7fd-efe954e751cb" />

**8. Aliens could walk past the player.** When we first played the full game the aliens just walked all the way to the bottom and nothing happened. I added a check so it's game over when an alien reaches the player.

## Testing

Run with `python -m pytest -v`. The tests use a pretend 500 x 500 screen and a plain 30 x 24 box as the alien, so no window opens and the right answers are easy to work out.

| Test | Req | Type | What it checks | Result |
|---|---|---|---|---|
| test_fleet_has_one_invader_per_row_and_column | FR-A1 | normal | 3 rows x 5 columns = 15 aliens | Pass |
| test_each_row_gets_its_own_points | FR-A2 | normal | top row 30, bottom row 10 | Pass |
| test_fleet_moves_right_away_from_edge | FR-A3 | normal | speed 70 for 1 second = 70 px right | Pass |
| test_fleet_reverses_and_drops_at_right_edge | FR-A4 | boundary | turns left and drops 18 px | Pass |
| test_fleet_reverses_at_left_edge | FR-A4 | boundary | turns right at the left edge | Pass |
| test_fleet_still_turns_when_outside_invader_is_shot | FR-A4 | boundary | edge uses the aliens that are left | Pass |
| test_empty_fleet_does_not_crash | FR-A8 | failure | no crash, `fire()` gives back None | Pass |
| test_bullet_moves_down | FR-A5 | normal | speed 250 for 0.1 s = 25 px down | Pass |
| test_bullet_removed_when_off_screen | FR-A5 | boundary | bullet removes itself | Pass |
| test_fire_comes_from_lowest_alien_in_column | FR-A6 | normal | bullet starts under the lower alien | Pass |
| test_speed_goes_up_when_invaders_are_shot | FR-A7 | normal | 1 shot: 30 → 36 | Pass |
| test_speed_does_not_go_past_max | FR-A7 | boundary | stops at max speed 200 | Pass |

<img width="750" alt="10-all-12-tests-pass" src="https://github.com/user-attachments/assets/23606220-0279-413c-80e2-b1f5846c83c9" />

Some things unit tests can't really check so I checked them by playing: the three aliens are easy to tell apart, the fleet is slow at the start and fast when there's only a few left, and bullets only come out of the bottom alien in each column.

## Use of AI

I used an AI tool (Claude) as a guide while building my part. I used it to:
- explain Pygame and pytest ideas I hadn't used before, like sprite groups, fixtures and elapsed time
- break the work into small steps so I could build and test one thing at a time
- help find the cause of errors when I was stuck, for example the indentation problem and the merge conflicts
- help write some of the code, including parts of the joined main.py

I didn't just copy it and move on. I typed a lot of my code myself, ran every step, took the screenshots, fixed my own mistakes along the way (like the wrong drop line and the `BACKGROUND` name) and made the decisions, such as lowering the fire rate after playing it and agreeing with the team that my main.py would be the game file. I went through everything it helped with until I understood it, and I can explain how all of my code works.

## Sources

**Module**
- COM4008 lecture readings 12.1–12.4 (Blackboard) – the `Invader` / `create_fleet` / `FleetController` structure, elapsed time, `row_designs` instead of subclasses, and putting tests in a `tests` folder
- COM4008 week 8 – requirements with IDs, Given/When/Then and normal / boundary / failure tests

**Pygame**
- [pygame.sprite](https://www.pygame.org/docs/ref/sprite.html) – `Sprite`, `Group`, `kill()`, `groupcollide()` and `spritecollide()`
- [pygame.Rect](https://www.pygame.org/docs/ref/rect.html) – `topleft`, `midbottom`, `colliderect()`, and why a rect only holds whole pixels
- [pygame.Surface](https://www.pygame.org/docs/ref/surface.html) – making the alien pictures and `set_colorkey()` for the see-through background
- [pygame.draw](https://www.pygame.org/docs/ref/draw.html) – `draw.rect()` for each square of an alien
- [pygame.time](https://www.pygame.org/docs/ref/time.html) – `Clock.tick()` for elapsed time and `get_ticks()`
- [pygame.key](https://www.pygame.org/docs/ref/key.html) – `get_pressed()` for moving the player in main.py

**Python**
- [random](https://docs.python.org/3/library/random.html) – `random.random()`, `random.choice()` and `random.seed()` in the firing test
- [Built-in functions](https://docs.python.org/3/library/functions.html) – `min()` / `max()` (and why they crash on an empty group), `int()`, `round()`, `enumerate()`
- [Indentation](https://docs.python.org/3/reference/lexical_analysis.html#indentation) – after the `def fire` problem

**Testing**
- [pytest getting started](https://docs.pytest.org/en/stable/getting-started.html) – test files and `python -m pytest -v`
- [pytest fixtures](https://docs.pytest.org/en/stable/how-to/fixtures.html) – the pretend screen and alien picture
- [pytest assert](https://docs.pytest.org/en/stable/how-to/assert.html) – reading the failure messages like `assert 456 == 450`

**Git and GitHub**
- [Basic branching and merging (Pro Git)](https://git-scm.com/book/en/v2/Git-Branching-Basic-Branching-and-Merging) – branches and the merge conflicts
- [git merge](https://git-scm.com/docs/git-merge) – `--ours` when keeping my main.py
- [git restore](https://git-scm.com/docs/git-restore) – getting my files back to the last commit
- [About merge conflicts (GitHub)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/addressing-merge-conflicts/about-merge-conflicts)
- [About pull requests (GitHub)](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests)
- [Linking a pull request to an issue (GitHub)](https://docs.github.com/en/issues/tracking-your-work-with-issues/using-issues/linking-a-pull-request-to-an-issue) – `Closes #1` in PR #5
