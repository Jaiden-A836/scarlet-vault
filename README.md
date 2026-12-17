# Scarlet Vault

Scarlet Vault is a platformer with Floaty Jump movement, Falling Blocks as hazards and Time Attack rules. It gets harder as you play, keeps your best score and has sound synthesized in code. Rust, browser window; covered by tests, no extra dependencies.

**Works on:** Windows, macOS and Linux. **Edition:** Rust, browser window.

## How it plays

| Part | Choice | What it does |
| --- | --- | --- |
| Movement | Floaty Jump | Slow, long jumps with lots of air time |
| Rules | Time Attack | Race the clock to the flag |
| Hazards | Falling Blocks | Blocks that drop from the ceiling |
| Look | Blueprint | Thin technical line drawing |
| Theme | Crimson Grid | Accent colour #FF33A3 |

Reach the flag before the timer runs out. Spare time is extra points. The field is 29 by 15 cells. The game gets faster with every
level, your best score is kept in the browser, and a game ends when you lose or after at most
951 ticks. Games are deterministic: the same `--seed` always plays out the same way.
All sounds and the music are synthesized by the program at start-up; no audio files are shipped.

## Play

You need [Rust](https://rustup.rs). Then, in this folder:

```bash
cargo run --release
```

Your browser opens the game. Left and Right to run, Up or W to jump. Hold a direction while jumping to leap forward. Press `Space` to pause and `M` to
mute. On-screen buttons work too. If the browser does not open, copy the address printed in the
terminal. Press `Ctrl+C` in the terminal to quit.

Options: `--seed N` replays a game, `--port N` fixes the port, `--no-open` only prints the address,
`--smoke` runs a quick self check and prints a JSON summary.

The window listens on `127.0.0.1` only and every request needs a random token printed in the address.

## Development

```bash
cargo fmt --check
cargo clippy --all-targets -- -D warnings
cargo test
```

## License

MIT, see [LICENSE](LICENSE).
