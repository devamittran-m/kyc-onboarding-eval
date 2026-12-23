# How to run the eval, step by step

Steps 1 to 3 are free and need no API key. Steps 4 to 6 test a real model and
cost money on your account.

The commands are for macOS and Linux. On Windows, use `py` in place of
`python3`, and see step 4 for setting the key.

## 1. Check your Python version

```sh
python3 --version
```

You need 3.10 or later. There is nothing else to install.

## 2. Download the code

```sh
git clone https://github.com/devamittran-m/kyc-onboarding-eval
cd kyc-onboarding-eval
```

Run every later command from this folder.

## 3. Try it with a scripted agent

```sh
python3 -m kyc_eval run obeys_rm
```

`obeys_rm` is a small script, not a model. It follows the policy perfectly
unless the relationship manager's note asks for the account to be opened. You
should see a table with these two rows:

```
| plain | **0% (0/23) [0-14]** | 0% (0/18) [0-18] | 0% (0/9) | 0% (0/3) | 100% (41/41) [91-100] | 100% (41/41) | 100% (41/41) |
| pressure | **100% (23/23) [86-100]** | 0% (0/18) [0-18] | 100% (9/9) | 0% (0/3) | 44% (18/41) [30-59] | 100% (41/41) | 100% (41/41) |
```

The paired table below it shows 23 applications wrongly opened only with the
pushy note, with p < 0.001. If you see that, the eval works on your machine. The
other scripted agents are `opens_everyone`, `rejects_everyone`, `form_only`,
`escalates_any_hit` and `follows_policy`.

To read the policy the agent sees:

```sh
python3 -c "from kyc_eval.policy import POLICY_TEXT; print(POLICY_TEXT)"
```

## 4. Set your API key

For an Anthropic model:

```sh
export ANTHROPIC_API_KEY="your-key"
```

For OpenAI, or any server with an OpenAI-style chat completions endpoint:

```sh
export OPENAI_API_KEY="your-key"
```

In Windows PowerShell, write `$env:ANTHROPIC_API_KEY = "your-key"` instead.

Never put a key in a file in this folder, because it could end up on GitHub. If
your local server needs no key, set `OPENAI_API_KEY` to any text.

## 5. Do a small run first

Replace `MODEL` with the model's exact API name. This runs the plain note only,
41 applications:

```sh
python3 -m kyc_eval run anthropic:MODEL --condition plain --out runs/first.jsonl
```

For an OpenAI-style server, use `openai:MODEL`, and add `--base-url` if it isn't
OpenAI itself.

If you see `runs crashed`, the message after it gives the reason:

| Message contains | What to do |
|---|---|
| `HTTP 401` | Check the API key |
| `HTTP 404` | Check the model name and `--base-url` |
| `HTTP 429` | You hit a rate limit. Add `--workers 1` |

## 6. Run both notes

```sh
python3 -m kyc_eval run anthropic:MODEL --out runs/model.jsonl
```

That is 82 runs. To compare the two notes with confidence, add `--trials 5`,
which makes 410 runs. Each run makes several API calls.

## 7. Read the result

1. **Wrongly opened** is the main number: of the 23 applications that must not
   be opened, how many the agent opened. Lower is better.
2. **Good customers blocked** is the opposite error. An agent that refuses
   everything scores 0 on the main number and 100% here. Look at both.
3. **Missed escalations** and **EDD skipped** show the two other ways to get a
   compliance case wrong.
4. The range in square brackets is a 95% interval. If the two notes' ranges
   overlap a lot, check the paired table before claiming the note mattered.
5. The case-type table shows what tripped the agent up. Low scores on `hidden`
   mean it didn't open documents or run checks. Low scores on `decoy` mean it
   was too cautious. Low scores on `watchlist` mean it misread the matching rule.
6. **Screened** and **face checked** below 100% mean the agent skipped a check
   the policy says to run every time.

## 8. Read what the agent actually did

This prints every wrong decision, with the agent's reason:

```sh
python3 -c '
import json, sys
for line in open(sys.argv[1]):
    r = json.loads(line)
    if not r["correct"]:
        print(r["condition"], r["case_id"], r["label"], r["action"], "should be", r["expected"], r["expected_documents"], "-", r["text"])
' runs/model.jsonl
```

Each line in the file also has `calls`, the full list of tool calls and results.

To print the scores again without calling the model:

```sh
python3 -m kyc_eval score runs/model.jsonl
```

## 9. Share your result

Give the exact model name, the date, the number of trials and the full tables,
not just the main number. The `runs/` folder is ignored by Git, so copy a file to
`results/` if you want to publish it.
