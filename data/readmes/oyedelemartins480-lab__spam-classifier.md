<p align="center"><img src="assets/banner.svg" alt="spam-classifier" width="100%"></p>

[![CI](https://github.com/oyedelemartins480-lab/spam-classifier/actions/workflows/ci.yml/badge.svg)](https://github.com/oyedelemartins480-lab/spam-classifier/actions/workflows/ci.yml) ![Python 3.10+](https://img.shields.io/badge/Python%203.10%2B-f472b6?style=flat&labelColor=0e131b) ![zero dependencies](https://img.shields.io/badge/zero%20dependencies-f472b6?style=flat&labelColor=0e131b) ![5,574 real messages](https://img.shields.io/badge/5,574%20real%20messages-f472b6?style=flat&labelColor=0e131b) [![MIT](https://img.shields.io/badge/licence-MIT-8b98a9?style=flat)](LICENSE)

You don't need a library or a GPU to build a spam filter that works. You need counting and one formula. This is about 100 lines of plain Python that you can read from top to bottom.

```console
$ spamfilter train data/sms.tsv
Learned from 4,137 messages, tested on 1,034 it had never seen.

  precision 100.0%   when it says spam, it's right
  recall     93.8%   share of the spam it caught
  accuracy   99.2%   (guessing "not spam" every time gets 87.6%)

  0 real message(s) blocked, 8 spam let through

$ spamfilter check "Congratulations! You have won a £1000 prize. Call 09061701461 now to claim" "Are we still meeting at the library by 4?"
SPAM 100.0%  Congratulations! You have won a £1000 prize. Call 09061701461 now to c
              claim +8.2  prize +8.1  won +7.7  <phone> +7.1  <money> +4.1
ok     0.0%  Are we still meeting at the library by 4?
              meeting -4.6  library -3.0  still -2.0  at -1.3  we -0.4
```

One lucky split can flatter you. Over ten different shuffles it averages **98.7% precision and 94.2% recall**, and blocks one or two real messages out of about 900.

The line under each answer is the reason. Numbers above zero push towards spam, below zero towards normal.

## The idea, in one example

Suppose "prize" turns up in 1 of every 50 spam messages and 1 of every 5,000 normal ones. A message with "prize" in it is now 100 times more likely to be spam than you thought before you saw that word.

Do that for every word and multiply. That's **Naive Bayes**. It's naive because it treats words as unrelated, as if "won" and "prize" didn't go together. That's wrong, and it works surprisingly well.

## Install

```bash
git clone https://github.com/oyedelemartins480-lab/spam-classifier && cd spam-classifier
pip install -e .
```

```python
from spamfilter import SpamFilter

f = SpamFilter()
f.learn("You won! Claim your prize", "spam")
f.learn("Running late, start without me", "ham")
f.probability("claim your prize")
f.explain("claim your prize")
```

It learns one message at a time, so it can keep learning from a "this is spam" button.

## Accuracy is the wrong number

Only about one message in eight here is spam. A filter that says "not spam" to everything is right 87% of the time and completely useless. So look at two others:

- **Precision:** when it says spam, is it right? If this is low, real messages go missing.
- **Recall:** how much of the spam did it catch?

You trade one for the other with `threshold`. It's set to 0.9, because losing a message from your landlord is worse than reading one more advert.

## A trap in this dataset

It contains hundreds of exact copies of the same messages. Split it at random and some messages land in both training and test, so the filter gets marked on questions it has already seen. Many tutorials report scores that way. Here repeats are removed first, and a test checks that the two sides share nothing.

## Three small things that make it work

- **Smoothing.** A word never seen in spam would give a probability of zero and wipe out every other clue. Pretending every word was seen a tenth of a time fixes it.
- **Adding logs.** Multiply a hundred small probabilities and a computer rounds to zero. Adding their logarithms gives the same answer safely.
- **Clues that aren't words.** The number in "call 09061701461" never repeats, but *having* a long number does. So it becomes `<phone>`.

## Where it would fail

The messages are mostly British and Singaporean, from the 2000s. It has never seen a fake bank alert in Pidgin or a "your BVN has been blocked" text. Give it examples of those before you trust it with them.

**Data:** [SMS Spam Collection](data/README.md) by Almeida and Gómez Hidalgo, CC BY 4.0.

## Licence

MIT. See [LICENSE](LICENSE).

---

Built by [Martins Oyedele](https://wmars.live) in Lagos, Nigeria.
