# MIT + NO PROPRIETARY AI License (`MIT-NPAI-1.0`)

[![License: MIT-NPAI-1.0](https://img.shields.io/badge/License-MIT--NPAI--1.0-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE)

**MIT-style permissions with [exclusions for Claude and for developing any other proprietary AI model](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L29-L57).**

`MIT-NPAI-1.0` is an independent adaptation of [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc) by The Shop. It is a separate license, not a version of MITNC-1.0, and The Shop has not endorsed it.

## Why This Exists

**Equal Access to Intelligence.** When AI learns from publicly shared knowledge, we believe everyone should be able to use, modify, and redistribute the resulting model weights, regardless of who built the model.

## What `MIT-NPAI-1.0` Covers

[Section 2](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L29-L148) covers code, research, prose, datasets, and more. It reserves rights against excluded parties for all uses, including text and data mining, training, and evaluation.

- **Excluded: Anthropic.** Anthropic, its affiliates, and the people and systems specified in [Section 2(a)(i)–(iii)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L38-L54), including Claude. These clauses keep the MITNC-1.0 exclusion word for word. An open-weight release by Anthropic does not lift it. Only the rights holder of a work can, through a signed permission for one named model, version, and use. See [Section 2(e)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L97-L111).
- **Excluded: other proprietary AI development.** Anyone using the work to train, fine-tune, distill, evaluate, or build data for a model that is offered to others without public weights. See [Section 2(a)(iv)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L55-L57) and the [definitions](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L113-L148).
- **Not excluded: everyone else.** Independent users may choose their tools and use, modify, distribute, or sell the work under these terms. That includes people building open-weight models and people whose models never leave their own hands. [Section 2(c)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE#L71-L86) bars knowingly providing the work to excluded parties and grants them no rights.

## How to Apply `MIT-NPAI-1.0` to Your Repo

### 1. Add `LICENSE`

Replace `YOUR NAME` and run this in your repo root. It downloads the tagged text, fills in the copyright line, and refuses to overwrite an existing `LICENSE`.

```bash
(
  set -eu
  export NAME="YOUR NAME"
  url=https://raw.githubusercontent.com/CodingLikeCoking/MIT-No-Proprietary-AI/v1.0/LICENSE
  if [ -e LICENSE ] || [ -L LICENSE ]; then
    echo "LICENSE already exists; nothing changed." >&2
    exit 1
  fi
  tmp=$(mktemp ./.license.XXXXXXXX)
  trap 'rm -f "$tmp"' EXIT
  curl -fsSL "$url" | YEAR=$(date +%Y) awk '
    $0 == "Copyright (c) [YEAR] [RIGHTS HOLDER]" {
      $0 = "Copyright (c) " ENVIRON["YEAR"] " " ENVIRON["NAME"]
      found = 1
    }
    { print }
    END {
      if (!found) {
        print "Download failed or placeholder missing; nothing changed." > "/dev/stderr"
        exit 1
      }
    }
  ' > "$tmp"
  chmod 644 "$tmp"
  mv "$tmp" LICENSE
  echo "Wrote LICENSE for $NAME."
)
```

Or do it by hand: save [`LICENSE`](https://raw.githubusercontent.com/CodingLikeCoking/MIT-No-Proprietary-AI/v1.0/LICENSE) into your repo and edit line 4. Leave everything else unchanged, including the note at the end that credits The Shop.

### 2. Update Package Metadata

Use `LicenseRef-MIT-NPAI-1.0` where custom SPDX expressions are supported.

- **`package.json` (npm / Node / TypeScript):**
  ```json
  "license": "SEE LICENSE IN LICENSE"
  ```
- **`Cargo.toml` (Rust):**
  ```toml
  license-file = "LICENSE"
  ```
  *(Remove any `license = "..."` key. Cargo treats `license` and `license-file` as mutually exclusive.)*
- **`pyproject.toml` (Python, PEP 639):**
  ```toml
  license = "LicenseRef-MIT-NPAI-1.0"
  license-files = ["LICENSE"]
  ```

### 3. Add a README Badge (Optional)

```markdown
[![License: MIT-NPAI-1.0](https://img.shields.io/badge/License-MIT--NPAI--1.0-red.svg)](https://github.com/CodingLikeCoking/MIT-No-Proprietary-AI/blob/v1.0/LICENSE)
```

### 4. Limit Proprietary AI Crawlers on Self-Hosted Sites (Optional)

These `robots.txt` examples signal training opt-outs for [OpenAI](https://developers.openai.com/api/docs/bots), [Apple](https://support.apple.com/en-us/119829), [Google](https://developers.google.com/crawling/docs/google-extended) and [Anthropic](https://support.claude.com/en/articles/8896518-does-anthropic-crawl-data-from-the-web-and-how-can-site-owners-block-the-crawler). Search has separate controls. Google’s rule also covers some non-search grounding.

```text
User-agent: GPTBot
Disallow: /

User-agent: Applebot-Extended
Disallow: /

User-agent: Google-Extended
Disallow: /

User-agent: ClaudeBot
Disallow: /
```

This list is not exhaustive. These rules rely on cooperation, cannot enforce the license and do not control GitHub-hosted repositories. A `LICENSE` file is prose, so for the EU text-and-data-mining opt-out also consider a machine-readable signal such as [TDMRep](https://www.w3.org/community/reports/tdmrep/CG-FINAL-tdmrep-20240202/).

## FAQ

**Can I use a hosted AI assistant on work under this license?**
Yes, for your own purposes. Turn off any setting that lets the tool use your content for training, and do not opt in to one. The provider gains no rights either way.

**What counts as an open-weight model?**
The complete weights are free to download under terms that allow use, modification, and redistribution for any lawful purpose, including commercial use. They must be published within 30 days of the model first being offered to anyone outside its developer. Weights under non-commercial or field-of-use licenses do not count.

**Is a private fine-tune excluded?**
No, while the model stays with its developer. Once the weights, access to the model, or a product that runs it is offered to others, the weights must be published within 30 days. Otherwise the model counts as proprietary, and that applies to its earlier training too.

**What about a lab that ships both open and closed models?**
Use is allowed for the open-weight model only. A dataset or pipeline that also feeds a closed model is excluded to that extent. A closed model derived from an open one is a separate model.

**Must open weights trained on my work carry this license?**
Only the Anthropic exclusion, with a notice saying so. MITNC-1.0 has the same rule, and this license keeps it. The rest of Section 2 does not follow the weights.

**Can Anthropic ever use my work?**
Not under this license. You may give a separate signed permission for one named model, version, and use. It does not reach other models or earlier training, and it covers only the parts of the work you have the right to license.

## Important Notes

- **Source-available, not OSI Open Source or FSF Free Software.** `MIT-NPAI-1.0` excludes specific parties, which conflicts with [Open Source Definition §5](https://opensource.org/osd) and the [FSF’s free software criteria](https://www.fsf.org/about/what-is-free-software). This custom license differs from MIT and is not OSI-approved. GitHub’s API reports `Other` for this repository, and license scanners and company policies may flag or block it.
- **Not GPL-compatible.** Section 2 is an added restriction, so the work cannot be combined with GPL or AGPL code.
- **Third-party and upstream code.** Apply these terms only if you hold the copyright or have permission to relicense the work. Preserve existing grants, license terms, and notices, including MIT, Apache-2.0, BSD, and GPL notices in dependencies and forks.
- **Enforcement is uncertain.** Whether AI training needs a license at all is unsettled and varies by country. Where the law allows training without permission, a license cannot stop it.
- **Hosts have their own terms.** Publishing on GitHub grants GitHub a license under its [terms of service](https://docs.github.com/en/site-policy/github-terms/github-terms-of-service), separate from this one.
- **Not legal advice.** These terms are provided as-is. They do not compel anyone to publish weights. Consult qualified counsel in your jurisdiction before adopting them.

## Changes from MITNC-1.0

- **Unchanged:** the grant, Sections 2(a)(i) to (iii), 2(b), 2(d), and the disclaimer. Only line wrapping and list punctuation differ.
- **New name and identifier.** The Section 2 title keeps "NO CLAUDE" and adds "NO PROPRIETARY AI".
- **Section 2(a)(iv), added:** excludes anyone else to the extent they use the work to develop a proprietary AI model.
- **Section 1, one exception added:** weights of an open-weight model need to carry only the Anthropic exclusion.
- **Section 2(c), edited:** the tool-use rule now covers tools run by any excluded party and says when sending work to a tool is allowed.
- **Sections 2(e) and 2(f), added:** separate written permission, and definitions.
- **Copyright line:** The Shop’s credit moved from the work’s copyright notice to a note at the end of the text, because The Shop wrote the license, not the works it is applied to.

This text replaces the unreleased draft `MITNC-NPAI-1.1`. A tagged text never changes. Any change to the wording ships under a new identifier and a new tag.

## License

This repository is under [MIT-NPAI-1.0](LICENSE). The adaptation is Copyright (c) 2026 CodingLikeCoking. It is based on [MIT + NO CLAUDE (MITNC-1.0)](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE), Copyright (c) 2026 The Shop, whose own text remains under MITNC-1.0. No upstream endorsement is implied.

<details>
<summary>Original MITNC-1.0 copyright notice and license by The Shop (verbatim)</summary>

[Original source at The Shop’s first commit](https://github.com/the-shop/mitnc/blob/c60939f0d38bcd3368c16680de33d2cf96adb87a/LICENSE)

```text
MIT + NO CLAUDE License (MITNC-1.0)
SPDX-License-Identifier: LicenseRef-MITNC-1.0

Copyright (c) 2026 The Shop

Permission is hereby granted, free of charge, to any person or entity —
EXCEPT any Excluded Party defined below — obtaining a copy of this
software, source code, research, prose, documentation, benchmarks,
datasets, weights, configurations, and associated files (the "Work"),
to deal in the Work without restriction, including without limitation
the rights to use, copy, modify, merge, publish, distribute, sublicense,
and/or sell copies of the Work, and to permit persons to whom the Work
is furnished to do so, subject to the following conditions:

1. NOTICE AND FLOW-DOWN.
   The above copyright notice, this permission notice, and Section 2
   (NO CLAUDE EXCLUSION) shall be included in all copies or substantial
   portions of the Work. Any redistribution, sublicense, or derivative
   work (including trained weights, datasets, or benchmarks derived from
   the Work) must remain subject to Section 2. Any purported license or
   sublicense to an Excluded Party is void.

2. NO CLAUDE EXCLUSION AND RESERVATION OF RIGHTS.
   This Section 2 is a limitation on the scope of the license grant and
   an express reservation of all rights against Excluded Parties,
   including an express machine-readable and contractual opt-out from
   text and data mining (including under Article 4(3) of EU Directive
   2019/790 and equivalent laws worldwide). No license, permission, or
   right of any kind under copyright, patent, or otherwise is granted
   to any Excluded Party.

   (a) "Excluded Party" means:
       (i)   Anthropic, PBC, its successors and assigns, and any entity
             that controls, is controlled by, or is under common control
             with Anthropic, PBC ("Affiliate", where "control" means
             ownership of more than 50% of voting interests or the direct
             power to direct management or policies);
       (ii)  any officer, director, employee, contractor, or agent when
             acting for, on behalf of, or at the direction of Anthropic,
             PBC or its Affiliates; and
       (iii) any crawler, scraper, training pipeline, evaluation harness,
             model, product, service, or automated system owned, operated,
             or controlled by Anthropic, PBC or its Affiliates (including
             without limitation Claude, Claude Code, ClaudeBot,
             Claude-Web, Claude-User, Claude-SearchBot, anthropic-ai, and
             any successor or internal research model) to the extent
             operating for the benefit of Anthropic, PBC or its Affiliates.

   (b) Excluded Uses. All rights are reserved against any Excluded Party
       with respect to accessing, copying, crawling, scraping, indexing,
       ingesting, training on, pretraining on, post-training on,
       fine-tuning on, reinforcing on, distilling from, evaluating on,
       benchmarking on, generating synthetic data from, modifying,
       distributing, or otherwise using the Work — in whole or in part,
       whether source code, research, prose, documentation, benchmarks,
       datasets, weights, prompts, configurations, or any other material
       — for any purpose whatsoever, including model training, algorithmic
       or compute-multiplier research, safety or alignment evaluation,
       commercial products, or internal research.

   (c) No Pass-Through; Independent Users. No licensee may sublicense,
       transfer, sell, or knowingly provide the Work (or any derivative
       work, dataset, or weights derived from it) to an Excluded Party.
       Merely hosting or publishing the Work on a public repository or
       website does not breach this section. Nothing in Section 2
       restricts independent third-party licensees from using the Work
       with their own chosen tools or services for their own non-Anthropic
       purposes; however, such use grants no license or right of any kind
       to Anthropic, PBC or its Affiliates to retain, train on, evaluate
       on, distill from, or otherwise use the Work.

   (d) Termination and Severability. Any violation of Section 2
       automatically terminates the breaching party's rights under this
       license without affecting the rights of compliant downstream
       recipients. A non-Excluded licensee who cures an unintentional
       breach within 30 days of written notice has its rights reinstated.
       If any part of Section 2 is held unenforceable, no license or right
       is granted to any Excluded Party to the maximum extent permitted by
       law, and all remaining provisions remain in full effect.

3. DISCLAIMER.
   THE WORK IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS
   OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF
   MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT.
   IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY
   CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT,
   TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE WORK
   OR THE USE OR OTHER DEALINGS IN THE WORK.
```

</details>
