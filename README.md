# aicWoB
Watch-only crypto address book. Multi-RPC balance check, QR share & local match.

aicWoB is a watch-only crypto address book. It remembers your addresses so you don't have to — because honestly, your brain has better things to do than memorize 42-character hex strings.

It checks balances from RPC providers you configure. It tells you whether an address someone just showed you is actually one of yours. Then it quietly steps aside and lets you get on with your life.

WHAT YOU CAN DO
Save addresses with labels you choose — any standard format (0x EVM, BTC, and friends). Name them something you'll actually recognize.

Sort them into folders — COLD STORAGE, DEFI, "stuff I forgot about." We don't judge. We organize.

Check ETH and ERC-20 balances across EVM networks using custom RPC providers you pick yourself.

Match any address against your list — scan a QR, paste it, load it from an image, or type it like it's 2013.

Share your addresses as standard QR codes — no proprietary nonsense.

Back everything up as readable JSON — your data, your format, your escape hatch.

MULTI-POINT BALANCE CHECK (a.k.a. "trust me bro" insurance)
One of our favorite bits. Instead of trusting a single RPC provider, you can ask three (or more) at once and let the app compare their answers.

All agree? You get a verified number. Nice.

They disagree? You get a report showing exactly who said what. No silent disagreements. No mystery numbers. No "trust me bro."

THE MATCH SCREEN
Someone shows you an address. Is it one of yours?

Scan it. Paste it. Type it. Load it from a picture. Whatever's easiest.

The answer comes from your list — not from us. No external lookups. No exposure. No "trust us, we did the math." Just a small, genuinely useful screen for that exact moment when you're standing at a counter and someone hands you a QR code like it's a secret handshake.

SYNC MODES (for the cautious — we see you)
SINGLE — One provider, one answer, fast. For when you just want the balance and a coffee.

ANY_AVAILABLE — Try providers in order until one replies. Like calling three friends, ranked by reliability.

MULTI_CHECK — Top N providers must all agree, or you get a full report of who said what. The cautious option. We respect it deeply.

ON PRIVACY
We don't need to know anything about you, so we don't ask.

No analytics. No crash reporting. No ads. No third-party SDKs phoning home. Nothing to opt out of, because nothing is collected. It's not a feature — it's just how it should be.

The app uses exactly two permissions:

INTERNET — Used only when you press SYNC or TEST, to send an HTTP request to the RPC provider you configured. No background traffic. No telemetry. No "anonymous diagnostics" wearing a friendly hat. If you never press SYNC or TEST, the app never touches the network. Pinky promise.

CAMERA (optional) — Used only if you want to scan QR codes with your camera. Scanning runs 100% offline on your device — nothing recorded, saved, or sent anywhere. Prefer not to grant camera access? No problem. Paste, type, or load QR images from your files instead. We're not the boss of you.

WHO THIS IS FOR
Cold storage holders checking balances without digging out the hardware every time (we know where it lives — the bottom drawer, behind the cables).

People meeting in person, verifying addresses without squinting at a screen like it's a ransom note.

It's the app you open when someone says "send it to this address" and you reply "let me check."
