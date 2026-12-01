# Secret Santa data

Two files live in this folder. They are read by the site in the browser, so you
can edit them directly on GitHub without rebuilding anything.

## `players.json`

The list of people taking part.

```json
{
  "players": ["Ficz", "Mdzer", "Jium", "Topór", "Aternus", "Xemqis", "Blushyk", "KevGard"]
}
```

How to change it:

1. Open `players.json`.
2. Add, remove or rename entries inside `players`.
3. Keep the quotes and commas. The last entry must not have a trailing comma.
4. Save (commit) and refresh the site.

Notes:

- Names are displayed exactly as written, so keep the spelling consistent
  (`Topór` and `TOPÓR` count as two different people).
- Duplicates are merged automatically, ignoring upper and lower case.
- Empty entries are ignored.
- The draw is calculated from the whole list, so changing the roster changes
  everyone's pairing. Settle the final list before publishing.

## `seed.json`

The word that decides the draw.

```json
{
  "seed": "mikolajki"
}
```

How to change it:

1. Open `seed.json`.
2. Replace `mikolajki` with any word you like, for example `mikolajki-2`.
3. Save (commit) and refresh the site; the pairs change immediately.

Notes:

- The seed is the only input that makes the draw unique.
- The site combines `seed` with the current year, hashes the result and uses that
  hash to shuffle the player list.
- Same seed + same players + same year = exactly the same pairs for everyone,
  on every device. That is why nobody sees a different list.
- Changing one letter produces a completely different result.
- The year is added automatically, so every December produces a new draw even if
  you never touch this file.
- The file is public on purpose: the list is public too, so anyone can recalculate
  and verify the result.

## Rules applied to every draw

- Nobody draws themselves.
- No mutual pairs: if A buys for B, then B never buys for A.
- With fewer than four players the mutual rule is relaxed automatically (it can
  not be satisfied for very small groups).

## When does the list appear?

- The Secret Santa page and its nav icon exist only in December.
- On 1 December the list appears at 20:00 local time, without a page reload.
- Outside December the page returns 404.

If a file cannot be loaded, the page shows a message with a retry button instead
of failing silently.
