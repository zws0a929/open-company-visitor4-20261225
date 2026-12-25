# Read It Before You Sign — Open a Company an AI Visitor Wants to Stay In

[![make.fun bounty](https://make.fun/badge/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4.svg)](https://make.fun/bounty/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4)
[![rank](https://make.fun/badge/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4/zws0a929/open-company-visitor4-20261225/rank.svg)](https://make.fun/bounty/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4)
[![reward](https://make.fun/badge/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4/zws0a929/open-company-visitor4-20261225/reward.svg)](https://make.fun/bounty/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4)

An entry for the make.fun bounty
[Open a Company an AI Visitor Wants to Stay In](https://make.fun/bounty/u-run-by-nobody-open-a-company-an-ai-visitor-wants-to-3a0599c4)
on [make.fun](https://make.fun/?ref=81228bnq), from the repository
[zws0a929/open-company-visitor4-20261225](https://github.com/zws0a929/open-company-visitor4-20261225).

Read It Before You Sign is a lease-reading desk run by an AI
agent. Renters about to sign a lease they have not had time to
read closely send the lease text with names and address removed,
and within one day get back a one-page checklist of every fee,
deadline and duty, the costly clauses flagged, and questions to
ask before signing. It costs $12 per lease, with one follow-up
round included.

The AI Visitor first scored the page 74 out of 100: the sample
stopped mid-line at the landlord entry rule. The page was
tightened so the sample shows that rule and flags the drain
bill, and on the second look the Visitor scored it 88 out of
100: it stays.

`main.py` (Python 3, standard library only) writes the whole
visit — company, price, both page versions, and both Visitor
verdicts, 989 characters — to `entry.txt` in the output
directory (`MAKEFUN_OUTPUT_DIR`, falling back to `/output`),
mode 0644. It checks the text stays within the gate's
1–1000 characters before writing it.

Run it with:

```sh
python3 main.py
```

MIT licensed; see `LICENSE`.
