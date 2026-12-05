# The LLM Plinko Machine

An interactive explainer for how large language models generate text, built on
a Plinko board. Each ball drop samples one token; the model's scores lean the
pegs, and the landed token becomes context for the next drop.

## Use it

**https://jokajak.github.io/playground/llmplinko/**

## How to run locally

It's a single `index.html` with no build step, so you can open it directly or
serve it like the other utilities:

```sh
cd llmplinko
python3 -m http.server 8000
# then visit http://localhost:8000/
```

The only external request is Google Fonts; without it the page falls back to
system fonts.

## How to use

Eleven short lessons, each adding one idea and one control to the same board.
Lessons unlock one at a time; each has a small "Try" challenge, but you can
always move on. Progress is remembered in your browser.

1. **Drop** — one ball samples one token.
2. **Odds** — peg leans encode the odds; batches of 200 or 10,000 drops
   estimate them. "Plain pegs" shows the binomial pile-up of an unbiased board.
3. **Loop** — drop, append, repeat: autoregressive generation.
4. **Temperature** — raw scores vs. odds, greedy mode, and entropy.
5. **Filters** — top-k and top-p, applied in that order with rescaling.
6. **Context** — hidden instructions change every score (shown in
   percentage points).
7. **Branch** — tap a token to rewind and resample; the old version stays as
   Branch A.
8. **Thinking** — answering directly vs. writing steps first; steps become
   context for the answer, which can help or carry a slip forward.
9. **Extra effort** — voting (not reasoning) and steps with a checker, compared
   across three scenarios. Each strategy wins somewhere
   and loses somewhere.
10. **One drop** — a support-ticket sorter comparing an ordinary model that
    writes text (and sometimes writes answers your code can't accept) with a
    single-drop model limited to fixed valid answers, inspired by TypeSafe's
    [Jev](https://typesafe.ai/blog/introducing-system-one-models-and-jev).
    Includes a calibration check: when a model says 90%, how often is it right?
11. **Recap** — everything unlocked, plus where the analogy breaks down.

## How it works

- **Toy model.** A handful of hand-written rules score 8 candidate tokens
  from the last one or two tokens, the chosen instructions, and topics seen
  earlier. It is not a neural network.
- **Decoder.** Numerically stable softmax with temperature, then top-k, then
  top-p, renormalising after each step. Ties break by original order.
- **Peg maths.** Seven rows of fair pegs would give a binomial distribution
  (1, 7, 21, 35, 35, 21, 7, 1 / 128). Instead, each peg's chance of bouncing
  right is the conditional probability of a path that ends in each slot, so
  balls land in each slot with exactly the decoder's probability.
- **Reasoning lab.** Odds are hand-set per scenario to illustrate trade-offs.
  The animated run and the 200-trial comparison use the same strategy code.
  Drops and checks are toy counts, not tokens, latency or cost.

## License

Apache-2.0 — see [LICENSE](LICENSE).
