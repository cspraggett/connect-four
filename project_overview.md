# Connect Four: Rust Learning Journey

A multi-stage implementation of the classic Connect Four game, designed to deepen understanding of the Rust programming language through practical application.

## Core Objectives
- Master Rust fundamentals and advanced patterns.
- Implement game logic once and reuse it across different interfaces.
- Practice Test-Driven Development (TDD) to ensure robust and reliable code.

## Development Roadmap

### Phase 1: Terminal UI (TUI)
- **Tech Stack:** Rust, `ratatui`, `crossterm`.
- **Focus:** Core game logic (grid management, win conditions, gravity), terminal-based rendering, and input handling.

### Phase 2: Desktop Application (GUI)
- **Tech Stack:** Tauri, React, TypeScript, Rust.
- **Focus:** Bridging Rust game logic with a modern frontend via Tauri's IPC, state management, and polished UI/UX.

### Phase 3: Multiplayer Web Integration
- **Tech Stack:** TBD (considering NestJS or a Rust-based backend like Axum/Actix).
- **Focus:** Real-time communication (WebSockets), user sessions, and remote game state synchronization.

## Engineering Principles
- **TDD First:** All core logic must be driven by unit and integration tests.
- **Logic Isolation:** Decouple game rules from the presentation layer to facilitate Phase 2 and 3.
- **Idiomatic Rust:** Prioritize safety, performance, and clear ownership patterns.
