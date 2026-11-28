# Qonway — Quantum Game of Life

A browser-native Conway's Game of Life with a quantum-inspired probability-field mode. Zero install, open the HTML file.

Originally built at [Qiskit Camp Madrid 2019](https://madrid.qiskit.camp/); the Python/pygame prototype is preserved in `gol_1d/` and `gol_2d/` for reference.

## Run the web app

```
open web/index.html
```

Or serve the `web/` directory with any static server (e.g. `python3 -m http.server --directory web 8000`) and visit `http://localhost:8000`.

### Features

- Classical Conway rules (B3/S23) on a toroidal grid.
- Quantum-inspired mode: cells hold a probability in [0,1], updated by a smooth bump around Conway thresholds with configurable noise. Alpha encodes uncertainty.
- Draw and erase with pointer. Shift-drag erases.
- Named pattern library: glider, blinker, pulsar, R-pentomino, LWSS, Gosper gun, diehard, acorn.
- RLE import and export; shareable seed URL via `#seed=<RLE>`.
- Light and dark themes; follows OS, overridable.
- Onboarding companion that walks through the UI in four steps.
- Keyboard: `Space` play/pause, `N` step, `C` clear, `R` randomize, `Q` quantum, `?` help.

### AI-agent-ready

- `web/llms.txt` — machine-readable summary and URL shape agents can use to deep-link seeds.
- `web/ai.txt` — crawl and use policy.
- Schema.org JSON-LD (WebApplication, SoftwareSourceCode, FAQPage) inlined in the page.
- OpenGraph and Twitter card metadata.
- Verifiable source linked from every surface.

## Original Python prototype

The 2019 code uses `pygame` and `qiskit==0.10.2`, which no longer install on modern Python. It is kept for historical reference. See the original presentation in `presentation/n_dimensional_quantum_game_of_life.pdf`.

### 1D quantum variant

See `gol_1d/onedgameoflife.py`. Uses a 1D quantum register; produces superposition states by applying a Truth-Table oracle. The write-up of why the original circuit degraded past four qubits is in the slides.

### 2D semi-quantum variant

See `gol_2d/life.py` and `gol_2d/qrules.py`. Based on [arXiv:1902.07835](https://arxiv.org/pdf/1902.07835.pdf); the fully quantum kernel uses a quantum cloning machine to bring cells to life as an average of the neighbouring cells.

## Attribution

- Classical loop originally adapted from [adrianchifor/conway-game-of-life](https://github.com/adrianchifor/conway-game-of-life).
- Semi-quantum rules: [arXiv:1902.07835](https://arxiv.org/pdf/1902.07835.pdf).

## License

Apache-2.0.
