# Commands

Start a PR comment with a `/bot` command.

| Command | Who | Effect |
| --- | --- | --- |
| `/bot recheck` | anyone | Run the checks again |
| `/bot fix` | author, maintainer | Commit automatic fixes now |
| `/bot dispute <key> <reason>` | author, maintainer | Finding stops blocking; status stays pending until a maintainer decides |
| `/bot ready` / `/bot unready` | maintainer | Override the result |
| `/bot pause` / `/bot resume` | maintainer | Stop or restart the bot on this PR |
| `/bot ignore <check>` | maintainer | Turn a check off for this PR |
| `/bot resolve <key>` | maintainer | Accept a dispute; hide the finding |

Maintainer = write, maintain or admin permission, checked through the API.

Maintainers can also use the `prereview` workflow's **Run workflow** button (PR number, optional fresh model review; blank number = catch-up sweep).

## Commit status

| Status | When |
| --- | --- |
| failure | Blocking findings for the author to fix |
| pending | Required check, lint analysis or model review still running; paused or disputed |
| success | Nothing blocks (or `/bot ready`); PR gets `bot:ready-for-review` |
