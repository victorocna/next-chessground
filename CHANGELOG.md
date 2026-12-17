# Changelog

All notable changes to this project are documented in this file. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and versions follow
[Semantic Versioning](https://semver.org/).

## [Unreleased]

## [2.0.0] - 2026-12-17

Rewrite as a controlled board on chessground 10 and chessops: the app owns the position and the
board reports validated moves. Breaking for every 1.x app; see "Migrating from 1.x" below.

### Changed

- `NextChessground` is now `Chessboard` (default and named export).
- Styles are no longer injected on import.
- `onMove` receives `{ from, to, promotion, uci, san, fen }` instead of a chess.js instance.
- `readOnly` is split into `viewOnly` and `locked`; `premoves` is now `premove`.
- Check is computed from the position.
- ESM only, Node 20 or newer, React 18 or 19.
- Preferences are stored under the `localStorage` key `next-chessground`; 1.x values are not
  migrated.
- Tailwind classes are gone. Public class names: `next-chessground`, `next-chessground-board`,
  `next-chessground-promotion*`, `board-<id>`, `pieces-<id>`, `highlight`.

### Removed

- The ref API: `board`, `chess`, `undo`, `move`, `playPremove`, `cancelPremove`.
- Props `onFenChange`, `setPromoting`, `reset`, `skipValidation`, `editing`, `check`.
- The built-in flip button, settings modal and footer.
- `NextEditor`, `Stockfish`, `useChess`, `useChessground`, `constants`.
- Dependencies `chess.js`, `react-pure-modal`, `lodash-es`, `merge-class-names`, `store2`.

### Added

- Legal moves only; variants `chess960`, `kingOfTheHill` and `threeCheck`.
- Promotion picker over the board, with a `labels` prop and auto-queen on premove.
- Premoves survive unrelated re-syncs of the board.
- Snap-back of a legal move the app does not apply in `onMove`.
- Drawn arrows end where the pointer is released.
- `useBoardPrefs` preference store and move sounds.
- Building blocks: `Board`, `Promotion`, `useChessboard` and pure helpers such as `userMove`,
  `uciMove`, `toDests` and `boardState`.
- CSS custom properties for theming, listed in the README.
- TypeScript types (#7).

### Migrating from 1.x

| 1.x | 2.0 |
| --- | --- |
| `import NextChessground from 'next-chessground'` | `import { Chessboard } from 'next-chessground'` (the default export also works) |
| Styles injected on import | `import 'next-chessground/styles.css'` and `import 'next-chessground/pieces.css'` |
| `onMove={(chess) => ...}` | `onMove={(move) => setFen(move.fen)}` |
| `ref.current.move(from, to)` | `const move = userMove(fen, from, to); if (move) onMove(move);` |
| `ref.current.undo()` | Keep a history in state and set the previous `fen` |
| `ref.current.chess` | Derive from `fen` with `toDests`, `boardState`, `turnColorOf`, or your own chess library |
| `readOnly` | `viewOnly` for a picture, `locked` for an interactive board with input off |
| `premoves` | `premove` |
| Built-in flip button | `orientation` prop plus your own button passed as `children` |
| Settings modal | `useBoardPrefs` with `BOARDS`, `PIECES`, `SOUNDS` in your own UI |
| `Stockfish` | Removed. Drive your engine and apply replies with `uciMove(fen, uci)` |
| `NextEditor` | Removed |
| `useChess` | `useChessboard` (different API) or plain app state |
| `constants.initialFen`, `constants.emptyFen` | `INITIAL_FEN`, `EMPTY_FEN` |
| `isValidFen(fen)` | `isValidFen(fen, variant?)`, unchanged for standard chess |

## 1.5.2 and earlier

See the git history.

[Unreleased]: https://github.com/victorocna/next-chessground/compare/v2.0.0...HEAD
[2.0.0]: https://github.com/victorocna/next-chessground/compare/v1.5.2...v2.0.0
