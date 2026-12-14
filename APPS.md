# Apps tested from this repo

One brief per app in `briefs/`. Private app repos are read with the `SOURCE_REPO_TOKEN` secret: give that token read access to each app repo.

| App | Repo and branch | App id | Brief |
|---|---|---|---|
| Wingsuit Rush | ahmadkhudeish/parachute-game, game-services | com.wingsuit.game | briefs/wingsuit-rush.md |

Run one (2 Android, 2 iPhone):

```bash
gh workflow run agent-testers.yml -f source_repo=ahmadkhudeish/parachute-game -f ref=game-services \
  -f app_id=com.wingsuit.game -f brief=briefs/wingsuit-rush.md \
  -f android_personas=anna,malik -f ios_personas=clara,jonas
```

New app: add a brief, add a row, give the token access to its repo.
