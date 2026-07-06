# Multi-armed bandit simulator

An interactive, single-page web app that pits four classic multi-armed bandit
strategies against each other on a configurable set of "casino slot machines."
No build step, no backend — just a static `index.html`.

**Live demo:** _add your GitHub Pages URL here after deploying_

## What it does

You configure four slot machines (each with a mean payoff and a standard
deviation) and a pull budget, then watch four algorithms decide which machines
to play:

- **Pure greedy** — always plays the current best-average machine.
- **ε-greedy** — greedy, but explores at random with probability ε.
- **UCB** — plays by an optimistic upper confidence bound.
- **Thompson sampling** — samples from each machine's posterior and plays the winner.

### Metrics and visualizations

- Per-strategy cards: total reward, cumulative regret, and % of optimal pulls.
- Oracle max payoff (the unbeatable ceiling) and the best machine.
- Cumulative regret and cumulative reward over time.
- The machines' payoff distributions (overlap = difficulty).
- Arm-selection counts per strategy.
- A run log showing the exact machine each strategy picked over time.

Everything is reproducible via the **Seed** control, and dark mode is supported.

## Run locally

It's a static file — just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploy on GitHub Pages

1. Push this folder to a GitHub repository.
2. In the repo, go to **Settings → Pages**.
3. Under **Build and deployment**, set **Source: Deploy from a branch**,
   pick the `main` branch and the `/ (root)` folder, and save.
4. Your app goes live at `https://<username>.github.io/<repo>/`.

## License

MIT — see [LICENSE](LICENSE).
