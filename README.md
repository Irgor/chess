# Chess

Chess in the browser against a bot. You play with the white pieces.

**[Play it here](https://chess-irgor.vercel.app)**

The bot runs on a free server that sleeps, so its first move can take a minute or more.

## Why

I wanted to write the rules of chess myself and not use a library for the board. Every piece is a class that knows how it moves, and the game class puts it all together.

The bot is not mine: it uses [js-chess-engine](https://www.npmjs.com/package/js-chess-engine), behind [a small API](https://github.com/Irgor/chess-api).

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