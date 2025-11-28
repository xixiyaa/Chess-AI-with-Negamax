# Chess AI with Negamax + Alpha-Beta Pruning

## Overview
This project implements a full chess game using bitboards and a Negamax-based AI with alpha–beta pruning. The AI can play as Black against a human player and can be extended to support AI vs AI. All major chess rules are implemented, including:

- Legal movement for all pieces  
- Castling  
- En passant  
- Promotion  
- Check and checkmate detection  
- Move safety validation  

The AI uses a depth-limited Negamax search with alpha–beta pruning and a board evaluation function to choose strong moves.

---

## How to Run

### Start Options (from UI)
- **Play Chess (Vs Human)** – Human vs Human
- **Play Chess (Vs AI)** – Human (White) vs AI (Black)
- **Run Chess Move Generator** – Lists all valid legal moves (debug/testing)

---

## Rubric Requirements

### ✅ AI uses Negamax
The AI uses a recursive **Negamax** algorithm to evaluate moves from both sides using a single evaluation perspective.

Example from code:
```cpp
int Chess::negamax(std::string state, int depth, int alpha, int beta, int playerColor)
{
    if (depth == 0)
        return evaluateBoard(state, playerColor);

    int val = -negamax(nextState, depth - 1, -beta, -alpha, 1 - playerColor);
}
```

---

### ✅ AI uses Alpha–Beta Pruning
Alpha–beta pruning is used inside the negamax loop to skip branches that cannot improve the result.

Example from code:
```cpp
if (val > bestVal) bestVal = val;
if (bestVal > alpha) alpha = bestVal;
if (alpha >= beta) break; // Alpha-beta prune
```

---

### ✅ Negamax Depth ≥ 3
The AI searches at least **3 plies deep** (AI → Human → AI).

Code snippet:
```cpp
int maxDepth = 3;
int score = -negamax(nextState, maxDepth, -beta, -alpha, 1 - aiPlayer);
```

---

### ✅ Evaluation Function Implemented

The evaluation function scores each position using:

#### 1. Material Evaluation

Each chess piece has a fixed value:

| Piece  | Value |
|---------|-------|
| Pawn    | 100   |
| Knight  | 320   |
| Bishop  | 330   |
| Rook    | 500   |
| Queen   | 900   |
| King    | 10000 |

---

#### 2. Piece-Square Tables (Position Bonus)

Each piece receives bonuses or penalties based on board square.

Example (Knight PST):
```cpp
static const int knightPST[64] = {
    -50,-40,-30,-30,-30,-30,-40,-50,
    -40,-20,  0,  0,  0,  0,-20,-40,
    -30,  0, 10, 15, 15, 10,  0,-30,
    ...
};
```

This encourages:
- Central control
- Safer kings
- Active rooks
- Advanced pawns

---

#### 3. Evaluation Logic

Function:
```cpp
int Chess::evaluateBoard(const std::string& state, int playerColor);
```

Behavior:
- Adds values for AI pieces
- Subtracts values for opponent pieces
- Adds square-based bonuses
- Returns positive score if AI is winning

---

### ✅ AI Plays Better Than Random

This AI is not random. It:
- Uses real search
- Evaluates piece values
- Avoids losing material
- Prefers good positions
- Plays legal moves only
- Responds to threats
- Avoids checkmate

This is significantly stronger than random play.

---

## Challenges

### Sliding Pieces with Bitboards
Queen, rook, and bishop movement is computed using bitboard ray tracing:

```cpp
getRookAttacks(...)
getBishopAttacks(...)
getQueenAttacks(...)
```

---

### Move Safety
Every move is checked to ensure it does not expose the king:

```cpp
isMoveSafe(...)
isSquareAttacked(...)
```

This prevents:
- Illegal castling
- Self-check
- Illegal en passant
- Overlapping movement

---

### Performance Optimization
Alpha–beta pruning was required to:
- Reduce search time
- Allow real-time play
- Reach depth 3 without freezing

---

## AI Strength Summary

The AI:
- Captures hanging pieces
- Trades material well
- Castles safely
- Avoids major blunders
- Improves position gradually

Overall playing strength is comparable to a beginner/intermediate player.

---

## Final Notes

This project satisfies:

- ✅ Negamax AI
- ✅ Alpha–Beta Pruning
- ✅ Depth ≥ 3
- ✅ Board Evaluation
- ✅ Better than Random Play
- ✅ Full Game Rules

---

## Future Improvements (Optional)

- Transposition table
- Opening book
- Quiescence search
- Better move ordering
- Endgame evaluation

---

In **PowerShell or CMD**, run the following from project root folder:

```bash
# Step 1: Generate Visual Studio project files
cmake -S . -B build -G "Visual Studio 17 2022" -A x64

# Step 2: Build in Release mode
cmake --build build --config Release

✅ After building, your executable will be located at:

build/Release/demo.exe