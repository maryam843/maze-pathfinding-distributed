# Maze Pathfinding, Sequential and Distributed
[![CI](https://github.com/maryam843/maze-pathfinding-distributed/actions/workflows/ci.yml/badge.svg)](https://github.com/maryam843/maze-pathfinding-distributed/actions/workflows/ci.yml)

Running work in parallel sounds faster, but start-up costs can cancel the gain on small jobs. This project solves mazes with four strategies (two wall followers, BFS and A*), runs them one after another and in parallel with multiprocessing, MPI and Celery, and measures what the parallel runs actually buy.

## Key results

- **Shortest route:** BFS and A* find the 127-move route through the static maze, against 1,279 moves for the supplied right-hand wall follower.
- **A* does less work:** it expands 739 cells against 1,224 for BFS on the static maze.
- **Parallel is slower on small mazes:** every parallel back end was slower than one process on the static maze, because start-up costs more than the search.

![A* finding the 127-move route through the static maze, drawn cell by cell](figures/astar_static.gif)

**Tools:** Python, multiprocessing, MPI (mpi4py), Celery, RabbitMQ, Docker, pytest, Hypothesis, matplotlib, GitHub Actions

## Data

- No external dataset: every maze is made in code ([`src/maze_runner/maze.py`](src/maze_runner/maze.py)).
- A fixed static maze supplied with the original exercise, plus seeded random mazes that can be rebuilt exactly.

## Approach

1. Turned every maze into one shared problem format and solved it with four strategies.
2. Checked every returned route: it must start at the entrance, end at the exit and use only open cells.
3. Counted moves and cells expanded, and timed the search only, over 5 repeats.
4. Ran the same four jobs sequentially, in a process pool, over MPI and through Celery workers, checking that every back end solved the same maze.
5. Wrote fresh results on every run, and CI checks the tables in this README against them.

## Limitations

- The parallel timings rest on one large maze and one 4-core machine, so they change from machine to machine.
- The four parallel jobs are uneven, so the slowest one sets the finish time; this is not a parallel search.
- "Distributed" here means separate processes and a broker on one host, not a cluster.

<details>
<summary>Full results</summary>

Static maze (`results/static_maze.csv`, `results/summary.json`):

<!-- claims:static -->
| Strategy | Moves | Nodes expanded | Backtracks | Time ms (mean ± sd, 5 runs) |
|---|---|---|---|---|
| right-hand | 1,279 | 862 | 0 | 1.95 ± 0.38 |
| left-hand | 1,201 | 802 | 0 | 1.69 ± 0.31 |
| BFS | 127 | 1,224 | - | 1.38 ± 0.07 |
| A* | 127 | 739 | - | 1.29 ± 0.07 |
<!-- /claims -->

<!-- claims:headline -->
| Static maze | Moves |
|---|---|
| Right-hand explorer (provided) | 1,279 |
| BFS (mine, fixed) | 127 |
| A* (mine, fixed) | 127 |
| Reduction vs right-hand | 90.1% |
<!-- /claims -->

Random mazes, 10 seeded mazes per size:

<!-- claims:random -->
| Size | Strategy | Moves (mean ± sd) | Nodes expanded (mean ± sd) |
|---|---|---|---|
| 10 | right-hand | 21.2 ± 15.1 | 17.3 ± 7.9 |
| 10 | left-hand | 19.6 ± 12.4 | 16.5 ± 6.8 |
| 10 | BFS | 11.4 ± 4.2 | 19.7 ± 6.0 |
| 10 | A* | 11.4 ± 4.2 | 16.6 ± 6.9 |
| 30 | right-hand | 370.0 ± 213.9 | 225.3 ± 107.4 |
| 30 | left-hand | 288.4 ± 194.7 | 184.5 ± 103.8 |
| 30 | BFS | 78.6 ± 22.2 | 220.6 ± 58.1 |
| 30 | A* | 78.6 ± 22.2 | 186.5 ± 72.1 |
| 50 | right-hand | 1015.5 ± 589.7 | 621.2 ± 299.3 |
| 50 | left-hand | 774.7 ± 612.3 | 500.8 ± 301.4 |
| 50 | BFS | 224.9 ± 122.7 | 593.5 ± 246.7 |
| 50 | A* | 224.9 ± 122.7 | 512.1 ± 264.8 |
| 80 | right-hand | 3447.8 ± 1539.9 | 2127.3 ± 750.0 |
| 80 | left-hand | 3161.8 ± 1310.6 | 1984.3 ± 629.9 |
| 80 | BFS | 804.8 ± 350.4 | 2343.5 ± 670.4 |
| 80 | A* | 804.8 ± 350.4 | 2193.3 ± 743.0 |
<!-- /claims -->

<!-- claims:ratio -->
| Size | Mazes | A* nodes / BFS nodes (mean ± sd) |
|---|---|---|
| 10 | 10 | 0.837 ± 0.195 |
| 30 | 10 | 0.818 ± 0.157 |
| 50 | 10 | 0.833 ± 0.164 |
| 80 | 10 | 0.916 ± 0.086 |
<!-- /claims -->

Sequential vs parallel, wall time for all four strategies:

<!-- claims:backends -->
| Maze | Backend | Total wall ms (mean ± sd) | Work phase only ms | Repeats |
|---|---|---|---|---|
| static | sequential (1 process) | 6.70 ± 0.37 | - | 5 |
| static | multiprocessing (pool of 4) | 69.11 ± 15.95 | 47.27 ± 4.93 | 5 |
| static | MPI (-n 4) | 551.36 ± 13.98 | 3.66 ± 1.79 | 5 |
| static | Celery (4 worker processes) | 17.28 ± 7.62 | - | 5 |
| random-300-seed0 | sequential (1 process) | 207.47 ± 5.41 | - | 5 |
| random-300-seed0 | multiprocessing (pool of 4) | 171.98 ± 10.22 | 154.83 ± 9.07 | 5 |
| random-300-seed0 | MPI (-n 4) | 716.94 ± 32.44 | 101.51 ± 17.66 | 5 |
| random-300-seed0 | Celery (4 worker processes) | 117.47 ± 17.04 | - | 5 |
<!-- /claims -->

Every back end returns identical move counts:

<!-- claims:backend_moves -->
| Maze | Strategy | sequential | multiprocessing | mpi | celery |
|---|---|---|---|---|---|
| static | right-hand | 1,279 | 1,279 | 1,279 | 1,279 |
| static | left-hand | 1,201 | 1,201 | 1,201 | 1,201 |
| static | BFS | 127 | 127 | 127 | 127 |
| static | A* | 127 | 127 | 127 | 127 |
| random-300-seed0 | right-hand | 54,366 | 54,366 | 54,366 | 54,366 |
| random-300-seed0 | left-hand | 9,450 | 9,450 | 9,450 | 9,450 |
| random-300-seed0 | BFS | 3,422 | 3,422 | 3,422 | 3,422 |
| random-300-seed0 | A* | 3,422 | 3,422 | 3,422 | 3,422 |
<!-- /claims -->

Checked in CI by `scripts/check_readme_claims.py`. Figures are in [`figures/`](figures/).

</details>

## How to run

Python 3.12. From the repository root:

```bash
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt -r requirements-dev.txt
```

Solve mazes locally (no services needed):

```bash
python -m maze_runner --maze static
python -m maze_runner --maze random --size 50 --seed 3 --strategy astar --json out/astar_random50.json
python -m maze_runner.backends.multiproc --maze static
```

Regenerate results, figures and the GIF (written to `out/`, so the committed `results/` and `figures/` stay as they are), check the README tables and run the tests:

```bash
python scripts/run_benchmarks.py
python scripts/make_figures.py
python scripts/make_gif.py
python scripts/check_readme_claims.py
python -m pytest
```

`check_readme_claims.py` compares against the committed `results/` by default; add `--results out/results` to compare your own run (timings differ by machine, moves and nodes must match). Back ends that cannot run (no `mpiexec`, no Celery worker) are listed as "not run" in `summary.json` instead of failing. CI also runs `ruff check .`, `ruff format --check .` and `python scripts/pii_scan.py`.

MPI (needs Open MPI or MPICH; MS-MPI on Windows; add `--oversubscribe` on a machine with fewer than 4 cores):

```bash
mpiexec -n 4 python -m maze_runner.backends.mpi_run --maze static --out out/mpi_static.json
```

Celery (needs RabbitMQ on localhost; start the worker first, in its own terminal):

```bash
celery -A maze_runner.backends.celery_app worker -c 4 --loglevel=info
python -m maze_runner.backends.celery_client --maze static --out out/celery_static.json
```

Docker (RabbitMQ, one worker with 4 processes, and a client that runs the Celery benchmark and writes `results/docker/*.json`). Create `results/docker` first and let the container user write to it; on Linux set `HOST_UID=$(id -u)` in front of the command, as the CI `docker` job does:

```bash
docker compose -f docker/docker-compose.yml up --build --abort-on-container-exit --exit-code-from client
```

Optional settings: `CELERY_BROKER_URL` (default `pyamqp://guest@localhost//`), `MAZE_MP_START_METHOD` (`spawn`, `forkserver` or `fork`), `MPIEXEC` and `MPIEXEC_FLAGS`.

The suite has 159 tests (unit, Hypothesis property, regression, integration with real MPI ranks and a real Celery worker, and README command tests), at 96.28% coverage on Linux CI. The Windows CI runner collects 155 of them, and 10 of those skip because MPI and RabbitMQ are not installed there.

## Repo structure

```
src/maze_runner/       maze.py, explorer.py, constants.py (supplied), strategies.py, benchmark.py,
                       viz.py, cli.py, backends/ (multiproc, mpi_run, celery_*)
scripts/               run_benchmarks, make_figures, make_gif, check_readme_claims, pii_scan
tests/                 unit, property, regression and integration tests
results/  figures/     committed benchmark output and the figures drawn from it
docker/                Dockerfile, compose file, RabbitMQ config
docs/DECISIONS.md      design choices with alternatives and trade-offs
.github/workflows/     ci.yml: lint, Linux and Windows tests, secret scan, compose smoke test
```

## Licence and credits

The code is under the MIT licence (see [`LICENSE`](LICENSE)), apart from the supplied files below.

`src/maze_runner/maze.py` (maze class, generator and static maze pattern), `src/maze_runner/explorer.py` (right-hand explorer) and `src/maze_runner/constants.py` were supplied with the original exercise. Each keeps a header that says so and lists what was changed here. BFS, A*, the left-hand explorer, the parallel runners, the benchmark, tests and CI are this project's own code.
