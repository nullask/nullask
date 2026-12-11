<p align="center">
  <a href="https://dapp.nullask.com"><img src="img/hero.jpg" alt="Nullask. Ask anything. Hide the question. Privacy tools for AI agents that trade." width="100%"></a>
</p>

<p align="center">
  Your agent tells strangers about its next trade.<br>
  Each price request and each prompt gives it away. <b>Nullask hides the question.</b>
</p>

<p align="center">
  <a href="https://dapp.nullask.com"><img src="img/app.png" alt="Open the app" height="48"></a>&nbsp;
  <a href="https://dapp.nullask.com/guess"><img src="img/game.png" alt="Guess the trade" height="48"></a>&nbsp;
  <a href="https://docs.nullask.com"><img src="img/docs.png" alt="Read the docs" height="48"></a>
</p>

<br>

## One of these is real

<img src="img/wire.svg" alt="Eight price requests with a similar size. One is the real request of the agent. The provider cannot see which one." width="100%">

Make your own group:

```sh
npx -y github:nullask/nullask-decoys 40,000 USDC ETH 7
```

<br>

## Pick a tool

<p align="center">
  <a href="https://github.com/nullask/nullask-leak"><img src="img/leak.jpg" alt="nullask-leak. See what a request gives away." width="49%"></a>
  <a href="https://github.com/nullask/nullask-mask"><img src="img/mask.jpg" alt="nullask-mask. Give real names code names." width="49%"></a>
  <a href="https://github.com/nullask/nullask-decoys"><img src="img/decoys.jpg" alt="nullask-decoys. Hide one request in a crowd." width="49%"></a>
  <a href="https://github.com/nullask/nullask-mirror"><img src="img/mirror.jpg" alt="nullask-mirror. Get a quote. Ask nobody." width="49%"></a>
  <a href="https://github.com/nullask/nullask-mcp"><img src="img/mcp.jpg" alt="nullask-mcp. Put all of it in front of your agent." width="99%"></a>
</p>

<br>

## Change one URL

Start the proxy on your machine:

```sh
npx -y -p github:nullask/nullask-mcp nullask-proxy
```

Then give its URL to your agent as the RPC URL. Keep your agent code.

| What your agent sends | What the proxy does |
|---|---|
| A price request | Calculates the price on your machine, or hides the request in a group of 8 |
| A signed trade | Sends it on a private route |
| A prompt | Replaces known tokens, wallets and sizes with code names |
| Nothing | Keeps the decoys on their timer, so the traffic stays the same |

<br>

## Know the limits

- A trade on-chain is public. Nullask hides the plan before it.
- Decoys make a guess hard, not impossible. [Play the game](https://dapp.nullask.com/guess) and try it.
- The proxy hides prices on Ethereum. The [full list of limits](https://github.com/nullask/nullask-mcp#limits-of-the-proxy) is in its README.
- The sealed runtime, confidential payments and on-chain limits are in progress.

<p align="center"><sub>Apache-2.0 &nbsp;·&nbsp; <a href="https://dapp.nullask.com">App</a> &nbsp;·&nbsp; <a href="https://docs.nullask.com">Docs</a> &nbsp;·&nbsp; <a href="https://x.com/nullaskcom">X</a></sub></p>
