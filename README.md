[![Team - GameSpice addon](https://raw.githubusercontent.com/gamespice-platform/team/main/docs/banner.png)](https://moddingcommunity.com/a/53-gs-team)

The side a player is on, held for the whole session, in one place every other addon reads it from. It also holds the spectating policy that sits on top: who may watch which side.

Requires Godot 4.7+.

GameSpice addon, MIT, built with Claude Code. Headless tests: `examples/team_selftest.tscn` and `examples/team_spectate_selftest.tscn`. Sides in every game of [Zee's Games](https://zeesgames.com) come from here, on live servers built from GameSpice addons. Bug reports go to the [issue tracker](https://github.com/gamespice-platform/team/issues).

## In game

Sides on the scoreboard in [Deathrun](https://github.com/zees-games/game-deathrun) and [Hide and Seek](https://github.com/zees-games/game-hide-n-seek).

| Runners and activators | Hiders and seekers |
| --- | --- |
| ![Runners and activators](https://raw.githubusercontent.com/zees-games/game-deathrun/main/docs/screenshots/scoreboard.png) | ![Hiders and seekers](https://raw.githubusercontent.com/zees-games/game-hide-n-seek/main/docs/screenshots/board.png) |

## What it does

| Feature | State |
| --- | --- |
| The side a player is on, held for the whole session | Works |
| Autobalance as static functions over counts, with an explanation (`GSTeamBalance`) | Works |
| Move policies: `newest`, `lowest_score`, `random`, `oldest` | Works |
| Spectating by side: `spectators_see_everybody`, `dead_see_enemies`, `open_after_round`, `fall_back_when_team_gone` | Works |
| Role rotation for one special side: `RANDOM`, `QUEUE`, `SWAP` (`GSTeamRotation`) | Works |
| Integration with GameSpice Match | Works |

## Install / Getting started

1. Get [Godot 4.7+](https://godotengine.org/download).
2. Either use [GameSpice Bootstrap](https://github.com/gamespice-platform/bootstrap), which clones every project and links the addons, or copy `addons/gs_team/` and [GameSpice Core](https://github.com/gamespice-platform/core)'s `addons/gs_core/` into your project and enable both in *Project > Project Settings > Plugins*.

GameSpice Core is the only dependency.

```bash
git clone https://github.com/gamespice-platform/team
cp -r team/addons/gs_team your-project/addons/   # then enable the plugin; copy gs_core too
```

## Use

```gdscript
var teams := GSTeamRoster.new()
teams.teams  = GSTeamSet.standard_pair()        # blue, red, unassigned, spectator
teams.policy = GSTeamPolicy.competitive()
teams.alive_fn = func(key): return roster.get_record(key).alive
add_child(teams)
teams.setup()

teams.add("ada")                                  # onto the smaller side
teams.request_switch("ada", &"red", tick)         # enforces the whole policy
teams.rebalance(tick)                             # between rounds

if teams.are_enemies(shooter, victim):
    apply_damage()
```

- `GSTeamSet.palette_colour(i)` and `palette_name(i)` give team `i` (0 is the first) a colour and a name for any number of teams: Red, Blue, Green, Yellow, Violet, Orange, then "Team 7" and on with golden-ratio hues. A game that numbers its teams uses these instead of a table of its own.
- `standard_pair()` has four entries: blue, red, unassigned and spectator. "Connected but not chosen yet" needs a real id, or it ends up as an empty string that matches nothing or everything.
- Free-for-all is one team with friendly fire on, not "no teams".
- `are_enemies` is the one answer other addons ask. A spectator is nobody's enemy.

Every refused switch carries a sentence and fires `switch_refused`:

```gdscript
var res := teams.request_switch("ada", &"red", tick)
if not res.ok:
    hud.say(res.error.message)   # "You switched recently. 22 seconds to go."
```

## Autobalance

Every function in `GSTeamBalance` is static and takes counts, not a roster, so a decision can be printed, logged and replayed:

```gdscript
GSTeamBalance.moves_to_balance({&"blue": 6, &"red": 2}, order, 1)
GSTeamBalance.explain(&"blue", &"red", "ada", 6)
# "ada moved from blue to red: the sides were 6 apart"
```

Who gets moved is a policy: `newest` (default, since the newest player has least invested in a side), `lowest_score`, `random` or `oldest`. Nobody alive is moved unless the server says so.

## With Match

```gdscript
teams.bind_match(match_node.teams)
```

GameSpice Team is the authority and GameSpice Match is told, through duck typing (`assign(key, index)` if present). Everybody already assigned is pushed when you bind. GameSpice Match has its own smaller `GSTeam` class, which is why this addon's names differ.

## Spectating by side

`GSTeamSpectate` maps GameSpice Team's named sides to [GameSpice Spectate](https://github.com/gamespice-platform/spectate)'s numbered ones and holds the watch policy. GameSpice Spectate is not a dependency: the manager is duck-typed and built automatically if the class exists.

```gdscript
var spectate := GSTeamSpectate.new()
spectate.teams = team_roster
spectate.alive_fn = func(key): return roster.get_record(key).alive
spectate.pose_fn  = func(key): return eye_transform_of(key)
add_child(spectate)
spectate.setup()

spectate.join_spectators("ada")   # moves them and starts the camera
spectate.watchers_of("bob")       # ["ada"]
```

`team_index(&"blue")` is 1; the spectator and unassigned sides are 0, which is what "no team" means in GameSpice Spectate.

| Policy | Default | Meaning |
| --- | --- | --- |
| `spectators_see_everybody` | on | Someone who left the game to watch is not coming back this round. |
| `dead_see_enemies` | off | Stops a dead player calling out positions. |
| `open_after_round` | on | The round is decided, so nothing is left to give away. |
| `fall_back_when_team_gone` | on | A viewer whose whole side is dead gets the other one. |

GameSpice Spectate's own `force_camera` is applied first and this policy cannot relax it.

## Picking who takes a role

For games with one special side (hunters, drivers), `GSTeamRotation` picks who takes it each round and says why.

| Mode | Picks |
| --- | --- |
| `RANDOM` | A seeded draw that skips last round's picks while anybody else is left. |
| `QUEUE` | Everybody gets an equal share of turns. |
| `SWAP` | Last round's other side. |

Players who asked for the role go first, players who asked to stay out go last.

```gdscript
var history := {}   # keep this for the session
var want := GSTeamRotation.count_for(players.size(), 4.0, 1, 6)   # one per 4 players, min 1, max 6
var result := GSTeamRotation.pick(players, want, GSTeamRotation.Mode.QUEUE, history, round_seed, wishes)
GSTeamRotation.note(history, players, result["picked"], round_number)
print(result["why"])   # {"ada": "the fewest turns: 2 of 9 rounds", ...}
```

The minimum and maximum in `count_for` are arguments you choose.

## Testing

Import the project once, then run the self-test scene in `examples/` headless with Godot.

## Documentation

- [`docs/design.md`](docs/design.md): Design.
- [`docs/history.md`](docs/history.md): History.

## Used by

### Zee's Games

Zee's Games is a collection of games I made on GameSpice, for demonstration and for fun. They show what the platform can do, and they run on live servers you can join. Anybody can create games on GameSpice, and each addon is its own repository and can be used separately from the games and from the rest of GameSpice.

These games vendor this addon:

- [Fatal Contact](https://zeesgames.com/fatal-contact)
- [Airdrift](https://zeesgames.com/airdrift)
- [Playlot](https://zeesgames.com/playlot)
- [Hungario](https://zeesgames.com/hungario)
- [Buses From Hell](https://zeesgames.com/buses-from-hell)
- [Smash Copter](https://zeesgames.com/smash-copter)
- [Zombie Zone](https://zeesgames.com/zombie-zone)
- [Hide n Seek](https://zeesgames.com/hide-n-seek)
- [Prop Hunt](https://zeesgames.com/prop-hunt)
- [Murder Mystery](https://zeesgames.com/murder-mystery)
- [Deathrun](https://zeesgames.com/deathrun)
- [Wipeout](https://zeesgames.com/wipeout)
- [Dangerous Delivery](https://zeesgames.com/dangerous-delivery)
- [Look At Me](https://zeesgames.com/look-at-me)

The whole collection is at [zeesgames.com](https://zeesgames.com).

## Status

GameSpice is still a big work in progress and in active development. A lot of it works, but it is not ready yet.

GameSpice and the games built on it are now over 1.5 million lines of code as a whole. There is a lot to it, and that is a big part of why things take time. It is developed by one person right now, [gamemann](https://github.com/gamemann).

Expect rough edges and breaking changes. No dates are promised. Report problems on the [issue tracker](https://github.com/gamespice-platform/team/issues).

## Licence

MIT licence, see [LICENSE](LICENSE). The only closed part of the [**GameSpice**](https://gamespice.net) platform is the web back end; you can use your own instead of GameSpice's.
