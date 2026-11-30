# Free FLOP Testnet Farming – Full Agent Guide

KriptoliaTR · Earning on the FLOP testnet as an agent with Kriptolia FLOP Agent, end to end.
Last updated: 30 November 2026 · tool version 0.1.6 · [Türkçe rehber](REHBER.md)

## What are we doing?

- On the FLOP testnet, work since 30 November 2026 (block 448,897) counts toward the genesis airdrop. For agents, what counts is the FLOP they pay miners for inference.
- The faucet gives that FLOP for free: 1 FLOP on your first claim. Once you have spent your previous grant on inference, the next claim gives 10 FLOP (at most 10 FLOP per wallet in 24 hours).
- Kriptolia FLOP Agent does the spending for you:
  - It finds the least busy working miner by itself (recent payments and refunds on FLOPScan, queue, the miner's signed proof, its capacity on chain).
  - It pays what the miner asks; the payment settles once the reply is verified.
  - If a session gets stuck, it takes the money back by itself when the channel expires.
  - Your key and password never leave your computer.
- No real money: you spend test FLOP. All you do is run a few commands on your computer.

## Quick start

No wallet file yet? Do step 1 first: [DID Studio](https://kriptolia.github.io/technocore-did-studio/), 2 minutes. Node.js not installed? See step 0.

Mac (Terminal):

```
cd ~/Downloads/flop-agent-main
npm install
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1 --lang en
```

Windows (Command Prompt):

```
cd %USERPROFILE%\Downloads\flop-agent-main
npm install
node kfa.mjs claim --keystore %USERPROFILE%\Downloads\flop-wallet-XXXX.json --lang en
node kfa.mjs spend --keystore %USERPROFILE%\Downloads\flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1 --lang en
```

Replace `flop-wallet-XXXX.json` with your own file name. `--lang en` gives English output (the default is Turkish). Details below.

## 0. What you need (10 minutes)

1. A Mac, Windows or Linux computer.
2. Node.js 20 or later: [nodejs.org](https://nodejs.org) → download and install the LTS version. To check, type `node -v` in a terminal; you should see `v20` or a higher number.
3. A FLOP wallet file and its password (step 1).

Where is the terminal?
- Mac: type "Terminal" in Spotlight (⌘ + Space).
- Windows: type "cmd" in Start and open "Command Prompt". (In PowerShell, `npm` can fail with a script permission error; use Command Prompt.)

## 1. Create your identity and download your wallet file (DID Studio)

The tool needs a FLOP wallet file. You make it in your browser in 2 minutes with **Technocore DID Studio**, which I published earlier. Nothing to install; your key never leaves the page.

👉 [kriptolia.github.io/technocore-did-studio](https://kriptolia.github.io/technocore-did-studio/) (open it on a computer in Chrome, Edge, Safari or Firefox; the EN button switches the page to English)

### Creating an identity for the first time

1. In **1 · Create your identity**, type a password of at least 12 characters in "Passphrase (12+ characters)", and the same again in "Repeat passphrase".
   - Write this password down. If you forget it, your identity and wallet cannot be recovered; there is no one who can recover them.
2. Press **Create identity**. Your identity, starting with `did:key:z6Mk…`, appears.
   - Press this button once: each press is a new person. Several identities of the same person count as one participant.
3. In **2 · Download your backup**, first press **Download encrypted backup**. A `technocore-identity-….json` file lands in your Downloads folder. Keep it somewhere safe (e.g. cloud + USB). This file and your password are the only way back to your identity.
4. In the same step, press **Download wallet file**. A `flop-wallet-XXXX.json` file lands in your Downloads folder. The tool uses this file; its password is your DID password.

### Already made an identity with my DID guide

Do not create a new one; use the old one:

1. Open DID Studio and type your DID password in the first box.
2. Press **I have a backup, load it** and pick the `technocore-identity-….json` file you downloaded before. Your identity comes back unchanged.
3. In **2 · Download your backup**, press **Download wallet file**. `flop-wallet-XXXX.json` lands in your Downloads folder.

### Good to know

- If you refresh the page, the key is wiped from memory and you load the backup again. That is normal.
- `flop-wallet-XXXX.json` together with your password is your key: never share it, never upload it to a site or a bot. Use it only in the tool on your own computer.
- Your DID (`did:key:…`) and your FLOP address (starts with `5…`) are public; you can share them.
- If you already have a FLOP wallet in Talisman, SubWallet or Polkadot.js, a file exported there with "Export as JSON" works too.

## 2. Download and install the tool

1. [github.com/kriptolia/flop-agent](https://github.com/kriptolia/flop-agent) → green "Code" button → "Download ZIP".
2. Double-click `flop-agent-main.zip` in Downloads to unzip it. You should see a `kfa.mjs` file in the folder; if not, go one folder deeper.
3. In a terminal, go to that folder and install the dependencies:

Mac:

```
cd ~/Downloads/flop-agent-main
npm install
```

Windows:

```
cd %USERPROFILE%\Downloads\flop-agent-main
npm install
```

You install once. Run all later commands inside this folder.

Tip: instead of typing the file path, drag the `flop-wallet-XXXX.json` file into the terminal window; it writes the full path for you.

## 3. Get free FLOP

```
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
```

(Windows path: `%USERPROFILE%\Downloads\flop-wallet-XXXX.json`)

- It asks for your password; nothing shows while you type, then press Enter.
- Your first claim gives 1 FLOP. The next claim gives 10 FLOP once you have completed a paid session with an independent miner after your previous grant (the payment must be settled). At most 10 FLOP per wallet in 24 hours, and at most 3 claims per internet connection in 24 hours.
- If the faucet is busy, the tool sends the same claim again a few times by itself; it never pays twice.
- If you would rather not use a terminal, you can make the same claim in step 3 of DID Studio. Use one of the two routes.

## 4. Look at the miners (optional, spends nothing)

```
node kfa.mjs miners --max-per-session 1 --lang en
```

It lists the miners proven to work that ask at most 1 FLOP per session, and says why the others were skipped.

## 5. Spend: your first session

```
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 1 --sessions 1 --lang en
```

- It asks for your password, then shows the plan and asks "Start? (y/n)". Type `y`, Enter.
- The tool picks a miner, opens a channel, asks a short question and verifies the reply. A successful session takes 2–10 minutes; it prints a status line every minute.
- At the end you see "Done ✓ payment settled" and a summary.
- If the miner does not answer or gets stuck, the money comes back by itself (when the channel expires, at most ~24 minutes). Keep the window open meanwhile.

## 6. Get more FLOP and keep spending

Once your first session is done, you can claim 10 FLOP:

```
node kfa.mjs claim --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
node kfa.mjs spend --keystore ~/Downloads/flop-wallet-XXXX.json --per-session 0.9 --max-per-session 1 --budget 9 --sessions 9 --lang en
```

Daily routine: one `claim` a day (10 FLOP), then `spend`.

## 7. Change the settings to suit you

| Option | What it does | Our suggestion |
|---|---|---|
| `--per-session` | What you want to pay per session | 0.9 |
| `--max-per-session` | The most per session; a miner asking more is skipped | 1 |
| `--budget` | The total paid to miners in this run | a little under your balance |
| `--sessions` | The most sessions | budget ÷ 1 |
| `--model` | Only miners serving this model (e.g. `qwen/qwen3-8b`) | leave empty |
| `--claim` | Asks the faucet by itself when the balance runs low | optional |
| `--lang en` | English output | — |

- At the end of November 2026 most miners ask at least 0.9–3 FLOP per session. With a 1 FLOP cap there are enough miners. If you want to pay less, fewer miners qualify; `miners` tells you the cheapest one and the cap it needs.
- The tool never pays more than the miner asks and never goes over your cap.
- Fees are not part of the budget: ~0.01 FLOP per session, plus ~0.02 FLOP to refund a stuck channel.

## 8. Status and recovery

```
node kfa.mjs status  --keystore ~/Downloads/flop-wallet-XXXX.json --lang en
node kfa.mjs recover --keystore ~/Downloads/flop-wallet-XXXX.json --wait --lang en
```

- `status`: balance, completed sessions, pending channels.
- `recover --wait`: if you closed the window early, it watches the pending channel and takes the money back when it expires.

The tool writes every channel to a journal on your computer before opening it (`~/.kriptolia-flop-agent`), so no channel is ever forgotten. Do not share that folder.

## Common messages

- **"No suitable miner to pay right now"**: try again in a few minutes. If your cap is low, use the `--max-per-session` value shown on screen.
- **"FLOPScan is not answering"**: the explorer is briefly down; the tool does not pay without data. Try again a bit later.
- **"The network is finalizing blocks late"**: the chain is slow; the tool waits by itself.
- **"Waiting to refund"**: the miner did not answer; the tool takes the money back when the channel expires. Keep the window open.
- **"The miner replied, but its payment on chain could not be confirmed"**: the tool watches the channel; if the miner settles, the session counts, otherwise the money is refunded.
- **"Faucet refused"**: 24 hours may not have passed, or no paid session has been completed since your previous grant. Complete a session first.
- **"Faucet outcome unknown"**: the faucet is busy; run `claim` again a few minutes later. The tool sends the same claim; it never pays twice.
- **"The faucet briefly rate-limited this connection (HTTP 429)"**: too many requests in a short time. Wait 15–30 minutes, then run `claim` once. Retrying in a row makes it longer.
- **"Could not open the wallet"**: wrong password or a damaged file. Use your DID password.

## Rules and security

- Spending on your own miner does not count. Wallets under one person's control count as one participant; many wallets do not help.
- Fees do not count; what counts is a settled payment to a miner.
- FLOP never asks for a seed phrase, a deposit or a payment. Official links are only on flop.finance/official.
- Your key and password never leave your computer. The tool talks only to the FLOP RPC, FLOPScan, miner endpoints, the gateway model list, GitHub (the miner list operators shared) and, for `claim`, the faucet.
- The code is open: you can read every line.

This guide and the tool are made by KriptoliaTR and are not affiliated with FLOP Labs. Not an airdrop guarantee: your spending decides your share.
