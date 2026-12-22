# Quant Primer

A course site for probability, statistics, machine learning and the systems built on them.
Lessons open with a problem, exercises run in the browser, and each course ends in a timed test.

**Site:** https://jjzsilva9.github.io/quant-ml-primer/

## Pathways

Start with **Foundations** (about 24 hours): probability, statistics, machine learning and coding patterns.
Then pick a branch:

- **Quantitative research** (13 hours): modelling noisy market data, and decisions under uncertainty.
- **Machine learning research** (14 hours): deep learning from the gradients up, and weak signals.
- **Applied ML and computer vision** (19 hours): deep learning, vision systems, ranking, and models in production.

Two courses appear in two branches and count in both. Everything together is about 56 hours.

## Run it locally

You need Node.js 20+ and Python 3.

```bash
npm install
pip install numpy pandas scipy
npm run dev
```

`npm run check` validates the content, runs every exercise solution and builds the site.
Progress is stored in the browser; the site can export it to a file and import it on another device.

## How it was made

Built with [Primer](https://github.com/jjzsilva9/primer), a framework for generating course sites with
[Claude Code](https://claude.com/claude-code). The lessons were written by Claude Code. The books and
courses listed on each page set the scope and are recommended for further reading; their text isn't reproduced.
If you find a mistake, please open an issue.

Nothing here is investment advice. Licence: [MIT](LICENSE).
