# Sasuka

**Stake. Fight. Survive.**

---

Sasuka is a frost-themed PvP battle royale built natively on Avalanche. Players stake AVAX, choose snow abilities, and the last one standing takes the pot.

No idle waiting. No complex menus. You connect, you stake, you fight. Rounds take under two minutes. Winners walk away with the pot. Losers hit "Play Again" before the snow settles.

## How It Works

Every game follows three steps:

**1. Stake** — Drop your AVAX and enter a room. Pick your stakes: 0.1, 0.5, or 1 AVAX. Up to 10 players per room.

**2. Battle** — Each round, pick one of three snow abilities:

- *Ice Shield* — Blocks incoming damage
- *Blizzard* — Hits all enemies with moderate AoE
- *Avalanche* — Heavy single-target strike

There's a rock-paper-scissors twist: Avalanche pierces Shield. Shield blocks Blizzard. Blizzard punishes Avalanche users. Every choice matters.

Actions are committed and revealed on-chain using a commit-reveal pattern — no front-running, no peeking.

**3. Win** — Last one standing (or highest HP when the clock runs out) claims the pot minus a small protocol fee. Then do it again.

## Why Avalanche

Fast finality matters when you're resolving combat ticks every 10 seconds. Low fees matter when degens want to run 50 rounds in a sitting. Avalanche C-Chain gives us both without compromise.

Sasuka isn't a game that happens to be on-chain. It's a game that *only works* because it's on-chain — trustless stakes, verifiable randomness, instant settlement. The blockchain isn't the feature. It's the foundation.

## The Name

"Sasuka" comes from **"Sa Suka"** — Bahasa for *"I Like."* Because when you win the pot in under two minutes, that's exactly what you say.

## Built With

Solidity + Hardhat on Avalanche C-Chain. Next.js + TypeScript frontend. wagmi + viem for wallet interactions. Framer Motion for the frost.

## Building at Build Games 2026

Sasuka is being built during [Avalanche Build Games 2026](https://build.avax.network/build-games) — Avalanche's flagship builder competition. We're here to ship something real: a game that crypto-native players actually want to open every day. Quick rounds, real stakes, zero fluff.

Three features. All working. That's the whole pitch.

---

[Play Sasuka](https://sasuka.vercel.app/) | [Build Games 2026](https://build.avax.network/build-games)
