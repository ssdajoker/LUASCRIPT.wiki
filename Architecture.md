# LUASCRIPT Architecture: The Ternary Offensive

## Vision

LUASCRIPT is an experimental platform for AI-assisted coding and language analysis. Its core innovation is the **Ternary Abstract Syntax Tree (T-AST)**, a data structure that represents code not just syntactically, but also in terms of its semantic certainty.

Every node in our tree has a `state`:
*   `+1`: **Certainty** (The code's meaning is unambiguous)
*   `0`: **Ambiguity** (The code has multiple possible meanings without more context)
*   `-1`: **Contradiction** (The code is syntactically valid but semantically impossible)

## Core Architecture

The system follows a modern, multi-stage pipeline designed for clarity, scalability, and intelligence.

```
[Source Code] -> [Tokenizer] -> [Parser] -> [T-AST] -> [Agents] -> [Report]
```

### 1. The Tokenizer (`src/core/tokenizer.ts`)

*   **Function:** Lexical Analysis.
*   **Process:** Consumes a raw source code string and breaks it down into a stream of atomic tokens (e.g., `Keyword('let')`, `Identifier('x')`, `Operator('=')`). This stage uses simple, robust regular expressions to identify the basic "words" of the language.

### 2. The Parser (`src/core/parser.ts`)

*   **Function:** Syntactic & Semantic Analysis.
*   **Process:** Consumes the token stream and constructs the T-AST. This is the heart of the engine's intelligence.
*   **Context-Awareness:** The Parser maintains a **Symbol Table** (`src/core/symbol-table.ts`), which acts as its memory. When it encounters a variable declaration like `let x = 10;`, it records in the symbol table that `x` is a `number`.
*   **Ambiguity Resolution:** When the parser encounters an ambiguous expression like `a + b`, it queries the symbol table. If `a` and `b` are both known `number`s, it can resolve the ambiguity and create a high-confidence `NumericAddition` node (`state: 1`). If not, it creates a `BinaryExpression` node with `state: 0`.

### 3. The Ternary ALU (`src/core/ternary-alu.ts`)

*   **Function:** Core Logic Computation.
*   **Process:** Provides a suite of pure, static functions for ternary logic (`TAND`, `TOR`, `T_WAVE`, etc.). While the parser currently uses hard-coded logic, the ALU stands ready for Phase 4, where complex node interactions will be computed mathematically rather than parsed explicitly. It is the future of our engine's reasoning capabilities.

### 4. The agentic AI Layer (`src/agents/`)

*   **Function:** Analysis & Reporting.
*   **Process:** Once the T-AST is constructed, a suite of AI agents analyzes it.
*   **Resolver Agent (`src/agents/resolver-agent.ts`):** This is the first active agent. It traverses the completed T-AST, searching for nodes with `state: 0` (ambiguity). It then generates a report, or a "Resolution Proposition," detailing each ambiguity and its potential resolutions, ready to be presented to a user or another AI.

## The Campaign Victory

This architecture is the result of the successful **"Ternary Offensive"** campaign. We pivoted away from a fragile, monolithic regex-based system ("Regex Hell") to a robust, scalable, and intelligent pipeline. This foundation allows for the rapid development of new language features and more sophisticated AI agents.