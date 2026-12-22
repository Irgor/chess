# Chess

Chess in the browser against a bot. You play with the white pieces.

**[Play it here](https://chess-irgor.vercel.app)**

The bot runs on a free server that sleeps, so its first move can take a minute or more.

## Why

## Why

I made this to get solid at object-oriented programming, and it was a lot of fun. I wrote the rules myself, with no library for the board. Every piece is a class that extends `Piece` and knows how it moves, so the game can ask any piece for its moves without knowing which one it is.

The bot is not mine: it uses [js-chess-engine](https://www.npmjs.com/package/js-chess-engine), behind [a small API](https://github.com/Irgor/chess-api).

Aslo no AI here, not even for questions. When I got stuck I searched online and worked it out.

## What it has

- Moves and captures for all the pieces
- Castling
- Pawn promotion
- Check and checkmate

To find a checkmate, the game copies the board and tries every move of the player in check. If none of them saves the king, it is over.

## What is missing

- It lets you make a move that leaves your own king in check
- En passant
- Stalemate and draws

## Stack

Angular 16 and TypeScript.

## Run it

```bash
npm install
npm start
```

Open `http://localhost:4200`.

---

Built by [Igor Nascimento](https://github.com/Irgor)