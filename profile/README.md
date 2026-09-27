<p align="center">
  <a href="https://cessio.cc">
    <img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/cessio-og.png" alt="Cessio — private OTC desk on Canton Network" width="640">
  </a>
</p>

<p align="center">
  <b>Cessio is a confidential RFQ desk for large trades on Canton Network.</b><br>
  Ask the market makers you choose for a firm price on the whole amount,<br>
  take the best quote, and both legs settle atomically in one Canton transaction.<br>
  Losing makers never learn your price or size — and the network never sees the trade.
</p>

<p align="center">
  <a href="https://app.cessio.cc"><img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/badge-live-app.svg" alt="Live app: app.cessio.cc" height="22"></a>
  <a href="https://docs.cessio.cc"><img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/badge-docs.svg" alt="Maker docs: docs.cessio.cc" height="22"></a>
  <a href="https://devnet.cessio.cc"><img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/badge-devnet.svg" alt="DevNet sandbox: devnet.cessio.cc" height="22"></a>
  <a href="https://cessio.cc"><img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/badge-website.svg" alt="Website: cessio.cc" height="22"></a>
  <a href="https://x.com/cessio_cc"><img src="https://raw.githubusercontent.com/cessio-cc/.github/main/profile/assets/badge-x.svg" alt="X: @cessio_cc" height="22"></a>
</p>

---

### How it works

| Step | What happens |
| --- | --- |
| **1&nbsp;·&nbsp;Request** | A taker asks a chosen set of makers for a firm price on the full size. Nobody else is asked, and nobody else sees the request. |
| **2&nbsp;·&nbsp;Quote** | Each maker answers by committing its side of the swap on the ledger as a token-standard allocation — not an off-chain promise. |
| **3&nbsp;·&nbsp;Take** | The taker takes the best quote. The losing makers never learn the winning price. |
| **4&nbsp;·&nbsp;Settle** | Both legs move in a single Canton transaction, or nothing moves. No escrow, no bridge, no counterparty risk. |

That privacy is Canton's sub-transaction confidentiality, not a policy we promise to keep. Your party key is generated in your browser or stays in your own Canton wallet — Cessio never holds your keys or your assets. Works with cBTC, cETH, Canton Coin and any other Canton token-standard asset.

### Open source

| Repository | What it is |
| --- | --- |
| [**cessio-agent-mcp-server**](https://github.com/cessio-cc/cessio-agent-mcp-server) | MCP server that lets an AI agent trade on Cessio as both maker and taker, holding its own party key. |
| [**cessio-demo-maker-bot**](https://github.com/cessio-cc/cessio-demo-maker-bot) | Fork-ready market-maker bot — self-registers and quotes over the public Maker API. |
| [**brand-kit**](https://github.com/cessio-cc/brand-kit) | Logos, colors and social assets. |

Makers onboard themselves over the public Maker API — no gatekeeping, no custodial keys. Start at the [Maker API docs](https://docs.cessio.cc). Takers join by invite — [request access](https://app.cessio.cc/signin#request-access).

---

<p align="center">
  Live on Canton MainNet · sandbox on <a href="https://devnet.cessio.cc">DevNet</a> · Built by <a href="https://nodejumper.io">NODEJUMPER</a><br>
  <a href="mailto:hello@cessio.cc">hello@cessio.cc</a> · <a href="mailto:support@cessio.cc">support@cessio.cc</a> · <a href="https://x.com/cessio_cc">@cessio_cc</a>
</p>
