<p align="center">
  <a href="https://zeeekh35k.github.io/sms/">
    <img src="docs/assets/banner.svg" alt="SMS" width="840">
  </a>
</p>

<a href="https://zeeekh35k.github.io/sms/">⬆️ Open the SMS website</a>

<h1 align="center">SMS</h1>

<p align="center"><em>SMS toolkit: parse messages, extract OTP codes, score spam and generate forward rules from a CSV inbox.</em></p>

---

## What it does

- OTP/verification-code extraction
- Spam score with keyword rules
- Forward-rule generator (CSV)

## Quick start

```bash
git clone https://github.com/zeeekh35k/sms
cd sms
pip install -r requirements.txt
python -m sms scan
```

## Sample output

```text
12 messages | 3 OTP | 2 spam | top: +1 555 0100 (OTP)
```

## Ecosystem

Top open-source projects in this space (bundled snapshot): novu (40,000★), SmsForwarder (29,000★), logto (15,000★), SMSBoom (15,000★), kratos (14,000★)

## FAQ

**What can this SMS CLI do?** — Parse SMS exports, pull OTPs and flag spam.
**Does it need a phone?** — No — works on a CSV export.
**Is this investment advice?** — No. Educational use only.

## Citation

```bibtex
@software{sms,
  title = {SMS},
  author = {zeeekh35k},
  year = {2026},
  url = {https://github.com/zeeekh35k/sms}
}
```

Code: https://github.com/zeeekh35k/sms

## Disclaimer

Educational and informational use only.
