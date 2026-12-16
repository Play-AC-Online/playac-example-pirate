# Pirate Talk

A language pack (`"scope": "client"`) that makes the whole town talk like a
pirate: the villagers, Tom Nook, the letters in your mailbox and the choices
you give back. It changes only your own screen.

It holds none of the game's text. `language/rewrites.json` is a list of words
to swap, and the game applies it to the text on your own disc each time it
starts. Switch the mod off and the town talks as it always did.

## In the game

![before](media/before.webp)

Before: Tom Nook's hello with no mods.

![shop greeting](media/shop-greeting.webp)

After: the same hello with Pirate Talk.

![villager](media/villager.webp)

Twiggy, met for the first time. "You" is "ye" and "friends" are "mateys"; "cheepers" is still her own word.

![board](media/board.webp)

The notice board's own posts change too: "is", "yes", "your" and "and" in one notice.

## What changes

| The rule | What changes |
|---|---|
| `you` to `ye` | `You` gives `Ye`, `YOU` gives `YE`, `you're` gives `ye're` |
| `my` to `me` | but not in `army` or `myth` |
| `friend` to `matey` | `friends` has a rule of its own |
| `line_end` | some lines end in `, arr`, `, matey`, `, savvy` or `, me hearty` |

Bells stay Bells, and villagers and items keep their names.

## How the rules work

`rewrites.json` has two lists.

- `rules`: at each place the first rule that matches and fits is used, and its
  text is not read again. So a longer phrase stands before the words in it:
  `you guys` is above `you`.
- `"whole_word": true` leaves longer words alone. Every rule here uses it.
- `"case": "keep"` matches any case and writes the new word in the case it
  found. A few rules leave it out on purpose: `town` becomes `port`, and a
  `Town` in a name stays.
- A rule is skipped where its text would make the line too wide. So some words
  have two rules, a long one and a short one: `people` is `landlubbers` where
  there is room and `folk` where there is not.
- A rule can protect words too: `in person` is swapped for itself, so nothing
  below it touches them.
- `line_end`: each line of talk takes one of these by its number in the game,
  so the same line always ends the same way. Most are empty, because a pirate
  who says arr every time is hard to read.

## Install

In Play AC Online open **Settings**, then **Mods**. Paste
`github.com/Play-AC-Online/playac-example-pirate@v1.0.1` into **Install from a
GitHub link** and choose **Install**. Save your game and restart: the text is
built once, when the game starts. Only one language pack runs at a time.

To try a copy you changed before it is on GitHub, run `playac-mod pack` in its
folder and add the ZIP it makes in the same tab.

## Make your own

1. Copy the repository to your own account.
2. Change `"id"` in `mod.json` to your own, like `yourname.my-dialect`. Put your
   own account id in `playaconline.txt`, or delete that file: it shows the
   site whose repository this is when you submit a pack to its list.
3. Change the rules. Short words do the most work, because the game breaks its
   lines often and a rule never sees past a line break.
4. Run `playac-mod check`, play with it, and read what people say.
5. Tag the commit with the version, like `v1.0.0`.

Language packs are not uploaded to the mod list. They live on GitHub, and
players install them from there. You can submit yours to the list of community
language packs, in the same tab. The guide is at
[playaconline.com/modding/guides/language-packs](https://playaconline.com/modding/guides/language-packs/).

`media/` holds the pictures above, with their captions in `media/media.json`,
and `.playac/screenshots/` holds two for a listing. `playac-mod pack` and the
GitHub install leave those out, with this `README.md`, `CHANGELOG.md` and
`LICENSE`.

## License

MIT, see [LICENSE](LICENSE).
