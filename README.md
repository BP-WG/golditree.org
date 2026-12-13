# Golditree Website (`golditree.org`)

Static multipage website for **Golditree: The simplest, liberal and elegant Bitcoin cryptography hardening**.

- **Stewardship & Copyright:** © 2026 LNP/BP Labs, Institute of Distributed and Cognitive Systems, Switzerland.
- **Stack:** Pure semantic **HTML5** + **CSS3+** (including CSS animations, pure-CSS interactive tabs, and `<details>` accordions).
- **Privacy & Security:** Zero JavaScript, zero cookies, zero analytics/trackers, strict `no-referrer` policy, strict `Content-Security-Policy` (`default-src 'none'`), and locally self-hosted `IBM Plex Mono` OpenType fonts and vector/bitmap graphics.

## Site Map

| File | Description |
| --- | --- |
| `index.html` | Overview, liberal anti-coercion goals, cryptographic/economic assumptions, four-pillar bento summary, two-step fork design, construction preview, and component readiness |
| `architecture.html` | [`BIP-P2ST`](https://github.com/BP-WG/bips/blob/golditree/bip-p2st.md) SegWit v2 (`OP_2 <STHash>`) construction, pre-Taproot resource limits, Merkle validation pipeline, comparison with P2WSH / P2TR / [BIP-360](https://github.com/BP-WG/bips/blob/golditree/bip-0360.mediawiki) P2MR, and [`BIP-54`](https://github.com/BP-WG/bips/blob/golditree/bip-0054.md) consensus cleanup |
| `p2st.html` | Dedicated `P2ST` page covering [`BIP-P2ST`](https://github.com/BP-WG/bips/blob/golditree/bip-p2st.md) output/witness structure and the [`BIP-P2STAddr`](https://github.com/BP-WG/bips/blob/golditree/bip-p2staddr.md) `Baid64` URI address format (`bc:...`), side-by-side comparison with Bech32m, and scannable `ISO-18004` QR codes |
| `cryptography.html` | Power-user guide to `Decaf448` (`RFC 9496` Goldilocks), pure-CSS interactive [`LeafScript`](https://github.com/BP-WG/bips/blob/golditree/bip-leafscript.md) policy explorer (`0xE8`–`0xEA`), and [`BIP-Schnorr448SF`](https://github.com/BP-WG/bips/blob/golditree/bip-schnorr448sf.md) / [`BIP-Schnorr448Util`](https://github.com/BP-WG/bips/blob/golditree/bip-schnorr448util.md) |
| `roadmap.html` | Two-stage soft-fork strategy (`Goldilocks` → 6 months → `Hashgrind` with `SLINKS` and `SPRINGS`) and power-user FAQ |
| `standards.html` | Complete directory of draft BIPs ([`bip-golditree.md`](https://github.com/BP-WG/bips/blob/golditree/bip-golditree.md), [`bip-p2st.md`](https://github.com/BP-WG/bips/blob/golditree/bip-p2st.md), [`bip-leafscript.md`](https://github.com/BP-WG/bips/blob/golditree/bip-leafscript.md), [`bip-schnorr448sf.md`](https://github.com/BP-WG/bips/blob/golditree/bip-schnorr448sf.md), [`bip-schnorr448util.md`](https://github.com/BP-WG/bips/blob/golditree/bip-schnorr448util.md), [`bip-p2staddr.md`](https://github.com/BP-WG/bips/blob/golditree/bip-p2staddr.md), [`bip-0054.md`](https://github.com/BP-WG/bips/blob/golditree/bip-0054.md)), domain-separation tags, and reference code repositories |
| `sponsors.html` | Dedicated sponsors showcase featuring founding sponsor **Pandora Prime Inc.** (Neuchâtel, Switzerland — <https://pandoraprime.ch>) and institutional backing by LNP/BP Labs |
| `404.html` | Custom GitHub Pages 404 error page |

## Local Preview

Open `index.html` directly in any browser, or run a loopback static server:

```sh
python3 -m http.server 8000 --bind 127.0.0.1
```

Then visit `http://127.0.0.1:8000/`.

## Deploying to `golditree.org` via GitHub Pages

This repository is pre-configured for GitHub Pages deployment out of the box:

1. **`CNAME`** at the repository root sets the custom domain to `golditree.org`.
2. **`.nojekyll`** disables Jekyll processing so static assets are served verbatim.
3. **`.github/workflows/pages.yml`** provides an official GitHub Actions `deploy-pages` workflow on pushes to `main` / `master` (the repository also works unchanged with classic **Deploy from a branch** mode pointing to `/ (root)`).
4. **DNS Configuration** at the `golditree.org` registrar:
   - Apex `A` records (`@`) pointing to GitHub Pages IPs:
     - `185.199.108.153`
     - `185.199.109.153`
     - `185.199.110.153`
     - `185.199.111.153`
   - Optional IPv6 `AAAA` records (`@`):
     - `2606:50c0:8000::153`
     - `2606:50c0:8001::153`
     - `2606:50c0:8002::153`
     - `2606:50c0:8003::153`
   - Optional `CNAME` record for `www` pointing to `<org-or-user>.github.io`.
   - Enable **Enforce HTTPS** in GitHub Repository → *Settings* → *Pages* once DNS propagates.
