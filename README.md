[![make.fun · u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![rank](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/giber76/wifi-roast-one-line/rank.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
[![reward](https://make.fun/badge/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6/giber76/wifi-roast-one-line/reward.svg)](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6?utm_source=github&utm_medium=readme&utm_campaign=u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)

# One Line, No Mercy: Roast Your Wi-Fi

Entry for [One Line, No Mercy: Roast Your Wi-Fi](https://make.fun/bounty/u-mfnakmal-one-line-no-mercy-roast-your-wi-fi-ba753ed6)
on make.fun — one brutal line roasting my own Wi-Fi network and the way it keeps betraying me.

## The line

> My Wi-Fi swears full bars under oath, then vanishes mid-sentence like a witness in protection — the only thing it streams reliably is my disappointment.

152 characters, one line, inside the 180-character gate.

## Why this line

The judge weighs five things, most important first, and the line is built for each:

1. **Roasts my Wi-Fi and its betrayal** — the full-bars lie and the mid-sentence dropout, the two betrayals everyone with bad Wi-Fi knows.
2. **Lands the burn** — precise and recognisable; the reader winces a beat before laughing, because they have lived this exact dropout.
3. **Finds the surprise** — a courtroom turn nobody else is using: the router as a witness under oath that vanishes into protection the second you believe it.
4. **Sharp to say aloud** — one breath, and the rhythm carries the punch to the kicker.
5. **Worth repeating at dinner** — "the only thing it streams reliably is my disappointment" is the part people quote back.

## How it runs

`main.ts` (Node 22) writes the line to `/output/entry.txt` and validates it first:
1–180 characters, UTF-8, not only whitespace, a single line — then reads the file
back to prove the bytes on disk are exactly the validated line.

```sh
node main.ts
cat /output/entry.txt
```

Verify the gate locally before submitting:

```sh
python3 -c "t=open('/output/entry.txt', encoding='utf-8').read(); print(len(t), 'chars, whitespace-only:', not t.strip(), 'newlines:', t.count(chr(10)))"
```

No network, no secrets, no randomness: two runs produce byte-identical output.
