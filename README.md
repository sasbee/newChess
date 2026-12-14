# newChess

**newChess** is an enhanced chess variant built around a brand-new piece — the **Sentinel** — with a built-in AI opponent and persistent match history. It is a single self-contained HTML file: no build step, no dependencies, and no game data leaves your machine. It runs entirely offline — and it is also published on GitHub Pages (see below). The only network requests are the optional [Local LLM opponent](#play-against-a-local-llm), which talks only to a server on your own machine, and a [GoatCounter](https://goatcounter.com/) page-view counter (see [Analytics](#analytics)).

## Play locally

Open [`index.html`](index.html) in any modern browser (Chrome, Safari, Firefox, Edge). That's it — the file *is* the app.

- Play as **White or Black** — the side toggle starts a new game; for Black the board flips and the opponent moves first.
- Click a piece to see its legal moves, then click a destination square.
- Difficulty (**Easy / Medium / Hard**) can be switched at any time — or choose **LLM** to play against a local language model ([setup below](#play-against-a-local-llm)).

## Play online

The game ships with this repository through GitHub Pages:

**https://sasbee.github.io/newChess/**

On a phone, open the link and use **Share → Add to Home Screen** for an app-style icon. Once loaded, the game keeps working fully offline — the only network request is a single anonymous page-view ping to the counter (see [Analytics](#analytics)).

## The new rules

Every standard chess rule still applies — piece movement, check, checkmate, stalemate, the two-square pawn opening, and en passant — **except** where the rules below change things.

### 1. The Sentinel — a new piece ✦

Each side's **a-corner rook is replaced by a Sentinel**: White's sits on **a1**, Black's on **a8**. The Sentinel moves along ranks and files like a rook, with one twist:

- It **leaps over its own pieces** — they never block it, and it can never capture them.
- It **stops at the first square that is not its own**: an empty square (it moves there) or an enemy piece (it captures there).
- **Enemy pieces block it** — it cannot leap over an opponent.

> Think of a rook that passes straight through your own army, but is stopped by anything that isn't yours.

**Examples**

| Position (White Sentinel on a1) | Result |
|---|---|
| Own pawn on a2, empty a3 | Sentinel moves **a1 → a3**, leaping the pawn |
| Own pawn on a2, enemy knight on a3 | Sentinel **captures the knight on a3** |
| Own pawn on a2, empty a3, enemy rook on a4 | Sentinel can only reach **a3** — the empty square stops it before the rook |

The Sentinel's attack pattern (used for check detection) is exactly its move pattern: rays in four straight directions that pass over friendly pieces and stop at the first empty or enemy square.

*Opening fun fact:* on move 1 the Sentinel's only legal move is **a1 → a3** — it leaps the pawn on a2 and stops at the empty a3. Along rank 1 it can leap your entire back rank, but there is no square left to land on.

### 2. Kingside castling only

Queenside castling is removed — the a-corner now belongs to the Sentinel. Castling is available **kingside only** (White: king e1 → g1, rook h1 → f1; Black mirrored), under the usual conditions: the king and the h-rook have never moved, f1/g1 are empty, and the king is not in check and does not pass through or land on an attacked square.

### 3. Auto-queen promotion

A pawn that reaches the last rank **always becomes a queen**. There is no underpromotion choice.

### 4. En passant — standard

En passant is kept exactly as in standard chess.

### 5. Fifty-move rule — enforced automatically

If 50 moves by each side pass without a capture and without a pawn move, the game is an **immediate draw** (no claim needed). The rule is also respected inside the AI's search.

## Starting position

Back rank (White), left to right:

```
a1 ✦ Sentinel · b1 ♘ · c1 ♗ · d1 ♕ · e1 ♔ · f1 ♗ · g1 ♘ · h1 ♖
```

Pawns on rank 2. Black mirrors the setup (✦ Sentinel on a8, ♜ rook on h8). White pieces render with outline glyphs, black with solid ones; both Sentinels use the same ✦ star, colored by their owner.

## The AI opponent

- **Negamax search with alpha–beta pruning**, iterative deepening under a time
  budget, MVV–LVA move ordering, and capture-only **quiescence search** at the
  leaves — it never evaluates a position in the middle of an exchange.
- Evaluation: material plus computed positional terms — center control for every
  piece, pawn advancement, king safety (home on the back rank in the middlegame,
  centralized in the endgame, pawn shield), pawn structure (doubled, isolated,
  passed), the bishop pair, and rooks on open files and the seventh rank.
- **Easy** — searches up to 2 plies (0.4 s budget) plus ±0.4-pawn random noise:
  beatable, with the occasional blunder.
- **Medium** — up to 3 plies (1.5 s budget). **Hard** — up to 5 plies (2.5 s
  budget). On slower devices it settles at whatever depth fits the budget, so
  the interface stays responsive.
- Piece values: pawn 1.0 · knight 3.2 · bishop 3.3 · rook 5.0 · **Sentinel 5.2** · queen 9.0.

## Play against a local LLM

A fourth opponent sits beside Easy / Medium / Hard: pick **LLM** and the game
plays Black using a language model running **on your own machine**. It works
with [Ollama](https://ollama.com) and any OpenAI-compatible local server
(LM Studio, llama.cpp).

The design is **LLM proposes, engine referees**:

- Each turn the game sends the model the Sentinel rules in one paragraph, an
  ASCII board diagram (uppercase White, lowercase Black, `S` = Sentinel), the
  move list so far, and asks for exactly one move in from-to coordinates
  (e.g. `e7e5`).
- Every reply is validated against the engine's legal moves. Garbled or
  illegal answers get a correction and are retried — up to 3 tries.
- If the server is unreachable, or the model never produces a legal move, the
  built-in engine plays instead and an on-board notice explains why. The LLM
  can play weakly — it can never play illegally.

### Setup — Ollama

1. Install Ollama, then pull an instruction-tuned model:
   `ollama pull llama3.1:8b` (bigger models play better chess but think
   longer; anything instruct-tuned works).
2. Make sure the Ollama server is running: `ollama serve` (the desktop app
   runs it for you).
3. **Open the game from a local server** — not the hosted page and not the
   raw file. By default Ollama only accepts browser requests from pages
   served at `http://localhost`, and browsers block web pages from calling
   local servers for security. In the game folder run:

   ```
   python3 -m http.server 8765
   ```

   then visit **http://localhost:8765** (Safari may ask for local-network
   permission once — allow it).
4. In newChess pick **LLM**, leave the server at `http://127.0.0.1:11434`,
   press **Test connection**, and play. With the Model field blank, the first
   model the server reports is used.
5. Prefer to open `index.html` directly, or use another origin? Restart
   Ollama with `OLLAMA_ORIGINS='*' ollama serve` to allow any page.

### Setup — LM Studio (or any OpenAI-compatible server)

1. Load a chat model, open the developer / server tab, start the server
   (default port 1234) and **enable CORS**.
2. In newChess pick **LLM**, set the server to `http://127.0.0.1:1234`,
   press **Test connection**, and play.

The server URL and model name are remembered between visits (localStorage).
Matches against the LLM are recorded in history with the opponent type and
the model name. LLM mode is meant for the machine that runs the model —
the hosted page above cannot reach it by design.

## Match history & stats

Every finished match — win, loss, draw, or resignation — is stored **in your browser**:

- Primary store: IndexedDB database `enhanced-chess-db` (object store `matches`).
- Fallback: localStorage key `enhanced-chess-scores` when IndexedDB is unavailable.
- Each record keeps: date, difficulty, opponent (built-in AI or `llm`, plus the model name), result (`win` / `loss` / `draw`), how it ended (checkmate, stalemate, fifty-move rule, resignation), move count, duration, and your side.
- The sidebar shows lifetime stats: **matches played, wins, win rate**.
- **Export JSON** downloads every record; **Clear history** wipes them (with confirmation).

Match history never leaves your machine — no account, no server, no tracking of your games. (The hosted page pings GoatCounter once per load — see [Analytics](#analytics) — but nothing about your matches is sent.)

## Features at a glance

- Single file, zero dependencies, fully offline — also playable online via GitHub Pages (one anonymous page-view ping per load)
- Sentinel variant rules with legal-move highlighting and check indicator
- Easy / Medium / Hard AI, move list, game clock
- Choose your side — **White or Black** (board flips for Black)
- Optional **Local LLM opponent** (Ollama / LM Studio) — engine-refereed moves with retry and built-in fallback
- Sound effects with mute toggle, resign, new game, play-again banner
- Match history with stats, JSON export, and clear

## Analytics

The hosted page includes a [GoatCounter](https://goatcounter.com/) page-view counter — the same script you see in the [`index.html`](index.html) `<head>`:

```html
<script data-goatcounter="https://sasbee.goatcounter.com/count"
          async src="//gc.zgo.at/count.js"></script>
```

GoatCounter is a privacy-friendly, cookie-free analytics service. Each page load sends **one anonymous ping** with the page path — no cookies, no tracking across sites, no personal data. Match history, game state and everything else stay in your browser. The script lives in the shared `index.html`, so opening the file directly may still load the counter — it never affects the game, and it is meant for the hosted page.

## Repository layout

```
newChess/
├── index.html            # the entire game — open this
├── README.md
└── .gitignore            # keeps .env and other secrets out of the repo
```