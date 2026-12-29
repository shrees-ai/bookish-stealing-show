# The Great Bookish Stealing Show

A white elephant game with books, in one web page. Open one or steal one.

**Play:** https://shrees-ai.github.io/bookish-stealing-show/

![A game in progress](preview.png)

## Run a game

1. Add the players. Tap a name to mark someone away, and someone else can play for them.
2. Pick one book for each player, or tap **Auto-pick**.
3. Share your screen and tap **Start the show**. The host clicks for everyone.

On a turn, a player opens a wrapped gift or steals an opened book. If your book is stolen, you go again. A book locks after 3 steals. You can change that in **Settings**.

## Change the books

Tap **Edit list**. Each line is one book:

```
Title | Author | About
```

Add, change or delete lines, then save. To add a book quickly, paste its Amazon link and tap **Add**. For bigger changes, tap **Copy AI prompt**, paste it into any AI chat with what you want changed, and paste the answer back over the list.

To change a cover, tap the camera on a picked book, then paste a picture or a link.

## What it connects to

- No accounts, tracking, cookies or server. Games are saved only in your own browser.
- Book covers load from Amazon's image servers. Open Library is the backup, and fills in details when you add a book. Neither ever gets the players' names.
- Amazon links open a search only when you click one. They carry an affiliate ID, so the owner of this page may earn a commission. As an Amazon Associate I earn from qualifying purchases. Tables you copy from the page have plain links.
- Using your own copy? Change or remove `bookgiftpage-20` in `index.html`.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole game |
| `fonts/` | Inter, DM Serif Display and Archivo, with their licenses |
| `preview.png` | The picture shown when you share the link |

To run it on your computer, download the files and open `index.html`.
