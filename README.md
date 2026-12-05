# Indonesia in One Line

[![make.fun](https://img.shields.io/badge/make.fun-bounty-blue)](https://make.fun)
[![Indonesia in One Line](https://img.shields.io/badge/bounty-Indonesia_in_One_Line-green)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d)
[![$2 USDC](https://img.shields.io/badge/prize-%242_USDC-gold)](https://make.fun/bounty/u-rainaaprilia-indonesia-in-one-line-13ce195d)

Entry for make.fun **"Indonesia in One Line"** — one line of at most 280
characters promoting Indonesia to the world, judged pairwise by
z-ai/glm-5.3-flash on how vividly it pictures the country and how badly it
makes a first-time reader want to book a ticket.

## The line (181 characters)

> The sunrise over Bromo's ash sea turns the whole crater gold, a warung owner ladles rendang onto your rice with her bare hands, and your return flight starts to feel like a mistake.

## How it runs

`main.ts` (Node 22, standard library only, no network, no clock, no
randomness) writes the line — and only the line — to `/output/entry.txt`.
Two runs write byte-identical output.

Run locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
