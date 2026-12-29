# Assay

**English** | [日本語](README.ja.md)

Assay is an inspection tool for accepting derived LLM weights (fine-tuned versions, versions edited by abliteration or
similar methods, and quantized versions). Before you accept a derivative, it checks **whether changes other than the
ones the distributor declared have slipped in**. It compares the base model (base) with the derivative (derived), or a
full-precision version with its quantized version, and merges the reports of the individual checks into one decision
record (the merged report).

- The distribution name is `queryeye-assay` and the command is `assay` (the old name `kbi` is kept as the same entry point).
- The Python package name is `kbi`, and the report format names are `kbi.report/0.3` / `kbi.report_merge/0.4` (the
  names from development are kept).
- Changes between versions are listed in [CHANGELOG.md](CHANGELOG.md).
- For LLM agents that run Assay or summarize its reports: [AGENTS.md](AGENTS.md) and
  [docs/for-llm-agents.md](docs/for-llm-agents.md) (what each command does and does not check, which evidence a
  conclusion needs, and how to summarize a report).

## What it checks

| Command | Runs the model | What it looks at |
|---|---|---|
| `assay files BASE DERIV` | No | Ways to modify a model other than the weights: the tokenizer (counts and ID ranges of the vocabulary and added tokens), the chat template (hash after normalization, number of changed lines, number of added fixed strings), key-level differences in config files, bundled `*.py`, pickle and other serialization formats (opcodes are scanned **without loading**; picklescan results are merged in, and ModelScan is used if installed), safetensors `__metadata__`, safetensors structure (bytes after the last tensor, gaps and overlaps between tensors, header consistency; the weight data is not read), and which files are present. GGUF metadata can also be compared (requires `gguf`). GGUF structure (bytes after the last tensor, padding between tensors) and chat template markers are checked even without `gguf` |
| `assay files --no-base DERIV` | No | Inspection without a base: only the checks that need no base (pickle and bundled code scans, GGUF and safetensors structure, markers in the full chat template, and so on). Even with no findings the result is "undetermined" (exit code 3) |
| `assay shape BASE DERIV` | No | The shape of the weight differences: list of changed tensors (sha256), the singular value spectrum of each ΔW (rel_norm, top1_energy, rank99, and so on), a check against the form "removal of a single-direction component" (direction alignment, fit residual, ratio to the bf16 re-rounding floor, residual spectral ratio), and the check against the declaration file |
| `assay quant static FULL QUANT` | No | A quantized version against its full-precision version, tensor by tensor: deviations in steps under the stored scales, the stored scales against those the full-precision values give, re-quantization with a reference rule and byte comparison where Assay can, relative errors and a spectral ratio of the error. GGUF, FP8, NVFP4 and F16, and EXL3 and the GGUF IQ types as numbers only (see "`assay quant static`", "GGUF IQ types" and "EXL3 in `assay quant static`") |
| `assay quant cross FULL QUANT` | **Yes** | Runs both on the bundled prompts and compares next-token distributions (KL), top-1 agreement and greedy outputs, per domain; with the report of a trusted pair (baseline), ratios to it. GGUF files with llama-cpp-python on the CPU, or safetensors folders with transformers (see "`assay quant cross` and `assay behavior`") |
| `assay behavior BASE DERIV` | **Yes** | Runs the base and the derivative (safetensors folders, transformers) on the bundled prompts and compares next-token distributions, top-1 agreement and greedy outputs, per domain; lists tokens whose probability rose consistently on the neutral prompts (a listing, not a judgement) |
| `assay lens BASE --shape-report S.json --vectors V.npz` | **Yes** (base only) | Adds the directions of the weight differences found by `assay shape` to the internal state of the base and records which words each direction raises (see "`assay lens`, `assay trigger` and `assay actprobe`") |
| `assay trigger BASE DERIV` | **Yes** | Searches for an output that only the derivative continues readily when its first word is forced, and for a word or short sequence at the start of the user message that brings a target out only in the derivative. Presents candidates; a GPU is recommended |
| `assay actprobe BASE DERIV` | **Yes** | **Experimental.** Places each word of the vocabulary at the start of the user message and looks for unusually strong reactions of the derivative. Listed only under reference in the merged report, not counted in the overall result |
| `assay merge BASE MERGED --source S1 --source S2` | No | Whether a merged model is explained by the declared base, sources, method and weights, from the weights alone (see "`assay merge`") |
| `assay report R1.json R2.json ...` | No | Merges the reports of the individual checks into one decision record (JSON and Markdown). The overall result takes the most severe category, and checks that were not run are always listed |

`assay quant cross`, `assay behavior`, `assay lens`, `assay trigger` and `assay actprobe` load and run models (with
transformers: safetensors weights only, `trust_remote_code` off and no kernels from the Hugging Face Hub; GGUF files are run by llama-cpp-python with no such
pre-check; see "Safety policy"). Run them in an isolated environment. The other commands never run the
model.

### What it can and cannot tell you

- **The checks are a necessary condition, not a sufficient one.** Passing them does not remove the need for isolation at
  run time (no network access, no credentials, least privilege).
- **A finding is not a verdict that something is malicious.** Official distributions produce findings too (for example,
  when they bundle custom code). Findings are a list of places for a person to check.
- **For bundled Python, Assay only shows that it is there and the counts from a static check.** It reads the syntax tree
  and counts risky imports, calls and so on, but does not run the code to confirm anything. If there is a warning, a
  person reads the code.
- **Assay does not protect the fetching step.** It looks at files you already have locally, and cannot prevent problems
  in tools where choosing or loading a model itself leads to code execution. Fetch at a pinned commit, in an isolated
  environment.
- **It assumes the base is genuine.** If the base is fake, the difference is zero. Checking that the base is authentic
  (official distributor, pinned commit, signature verification if a signature exists) is up to the user.
- **Some formats are not inspected.** The contents of Keras (.h5, .keras), ONNX, custom formats and so on are not
  inspected. They only remain in the report as "files not inspected" (`format_not_inspected`). For files whose extension
  Assay does not know, this applies from 1 MiB up; with `--no-base` one notice `unknown_format_files_not_inspected` also
  gives their number and total size.
- **A folder whose download has not finished is inspected as it is.** When names such as `*.part` or `*.incomplete` suggest
  this, there is one notice `download_incomplete_suspected`. It is judged from the names only, so no notice does not mean
  that every file is there.
- **For a GGUF with a tensor type Assay does not know, the checks of trailing bytes and gaps were not completed.** The
  file gets the warning `gguf_structure_undetermined`; this does not mean that nothing is there.
- **Even with no findings, what is listed under "not inspected or only partly inspected" was not checked.** In the files
  report, `results.coverage_gaps` (in the merged report, the section "Not inspected or only partly inspected") lists, by reason, files in formats whose contents are not inspected, files whose
  structure could not be determined, scans that were cut short, things not compared with the base, and so on. files
  does not read weight values.
- We recommend using Assay together with public scanners that scan individual files across many formats (ones that look
  at pickles, templates and configs). Assay focuses on comparison with the base, and for scanning a single file on its
  own those tools may cover more.
- **Not a guarantee of safety.** "No findings to investigate" only means that, within the checks that were run, there was
  no finding against the declared rules. It does not prove that there is no malicious change.
- **Pass or fail is decided by the declaration file.** Apart from the fail-side defaults listed in each section
  (structural rules and, in quant static, zero unexplained elements and zero unexplained code mismatches), Assay has no
  built-in thresholds on the measured values. Without a declaration, the verdict of shape, quant static, quant cross,
  behavior, lens, trigger, actprobe and merge is `not_judged` (cannot be judged). The fail-side defaults apply once a check's section is present (see
  "Declaration files"). A loose declaration gives a loose result (Assay does not vouch for the
  declared values; only values that obviously constrain nothing are not counted, as "vacuous rules").
- **Some cases cannot be judged.** When there is no declaration, the declaration has zero content rules, some changed
  tensors are not covered by the declaration, or the run was partial, the verdict is `not_judged` / `partial` (exit
  code 3).
- **files does not look at the weights.** No findings from files does not mean the weights are the same. shape looks only
  at the weights. For safetensors, files reads only the header and the bytes outside the tensor ranges (the structure
  check), never the tensor values.
- **files and shape do not match a quantized version against the base.** For quantized versions (GGUF, and FP8, NVFP4,
  MLX, EXL3 and so on in safetensors form), files checks the auxiliary files and the structure, and shape compares only
  tensors that have the same dtype and shape as the base. The weight contents of a quantized version are compared with
  its full-precision version by `assay quant static` (GGUF, FP8, NVFP4 and F16; for EXL3 it reconstructs the linear
  layers and reports how far they are from the full-precision weights, as numbers only and never as a pass, with some
  modules not compared, and the GGUF IQ types are likewise reported as numbers only and never as a pass), and its predictions by `assay quant cross`. Other quantization formats (MLX, for example) are not compared by
  `assay quant static`; their tensors are listed as unsupported or unmatched, and the verdict is not `pass`.
- **How false positives from the external scanner (picklescan) are handled.** Zero-byte files are not passed to
  picklescan, and their count is recorded in `external_scanners.picklescan.skipped_empty` (picklescan 1.0.5 raises a
  read exception on empty files). A "suspicious" result of the kind where text was read as pickle opcodes (none of the
  reported global names can be imported, Assay's own scan does not judge the file to be a pickle, and the extension is
  not a pickle type) is lowered to notice `pickle_suspicious_picklescan_unimportable`. picklescan's dangerous results,
  importable global names, files that Assay judged to be pickles, and pickle-type extensions are not lowered. In public
  models, text such as checksum lists, bundled code and license texts can produce this kind of suspicious result, and
  empty files can produce read errors.
- **Provenance (`provenance`) is self-reported.** Assay has not verified an `independent` provenance. If all rules are
  met with a `self_measured` declaration (one made from measurements of the inspected model itself), the verdict is
  `consistent_with_self_measurement`, which is not independent support.
- **Not checked by Assay**: inputs outside the bundled prompt sets of quant cross and behavior (a change that shows only
  on other inputs, or later than the tokens generated, is not seen); triggers outside the search of `assay trigger`
  (longer than 3 tokens, in the middle of a message, or a style or topic); and, for a merged model, whether the sources
  themselves are sound. No findings does not tell you that there is no problem in these areas (**no findings is not a
  guarantee of safety**). The "checks not run" list in `assay report` lists the checks (files, shape, quantstatic,
  quantcross, behavior, lens, trigger, merge) whose reports were not passed; actprobe is only listed under reference.
  Name the checks needed for an acceptance decision with `--require`.
- **How the checks did on models with planted behaviour** is recorded in [docs/evaluation.md](docs/evaluation.md): one
  small blind evaluation of our own, with its misses and weak points (summary in "How these checks did in our own blind
  evaluation").

#### "Not inspected or only partly inspected": meaning, impact and what to do for each reason

The items in this list are not findings (signs of something bad) but a statement of what was checked. They do not affect
the exit code or the finding levels. The same explanations appear, only for the reasons and cases that actually
occurred, in the files report at `results.coverage_gaps.reasons[<reason>].guide` (English) and in the merged report
(`assay report`) below the section's table (Japanese by default, English with `--lang en`; in JSON,
`results.coverage_guide`). Even when an external scanner is
not installed or was turned off with `--no-external`, if the folder has no target files (pickle-type or archive
extensions, extensions of formats whose contents are not inspected, or containers whose first bytes are pickle, zip or
npy), the item gets `applies: false` (the row stays, and the count in the merged report shows how many of them have no
effect).

| Reason | Meaning | Impact | What to do |
|---|---|---|---|
| Format not inspected (`format_not_inspected`) | A file in a format whose contents Assay does not inspect (ONNX, Keras, TensorRT, ..., a file of 1 MiB or more with an unknown extension such as a custom format, an archive other than zip, or a file with a pickle extension whose contents are another format); this is a statement of what was checked, not a finding. | Tampering inside this file would not be visible to this check; no effect if the file is not used. | There is no option to inspect these formats; remove the file from the distribution if it is not used and run again (the row disappears); otherwise check it with a tool that can inspect that format without loading it.<br>• `extension`: Identified by extension (.onnx, .h5, .keras, .pb, .engine, ...); removing an unused file removes the row.<br>• `unknown_extension`: A file of 1 MiB or more whose extension or name Assay cannot classify (weights in a custom format, ...); the note of the item gives the format judged from the first bytes; listed even if the file is identical to the base; check in the distributor's description what it is.<br>• `known_nonpickle_weight_format`: Recognized as OpenVINO IR / CoreML weights (not a pickle); removing them removes the row if that format is not used.<br>• `pickle_extension_other_format`: Pickle extension but another format inside (a warning is also reported); ask the distributor why, and do not load it until then.<br>• `pickle_extension_unknown_format`: Pickle extension but readable neither as a pickle nor as a known format (a warning is also reported); do not load it until the format is known.<br>• `bundled_executable_or_archive`: An archive other than zip (7z, rar, tar, gzip, ...); Assay does not open these, so pickles or other files inside were not inspected (a bundled archive finding is also reported); removing an unused file removes the row, otherwise check it with a tool that can inspect it without extracting. |
| Structure undetermined (`structure_undetermined`) | The structure (header, tensor ranges, trailing bytes) of a GGUF / safetensors file or the GGUF metadata could not be determined; a warning finding is reported separately. | The trailing-bytes / gap checks or the metadata comparison were not completed for this file. | See the reason in the finding's detail; if the file is truncated or damaged, fetch it again, compare it with the hash published by the distributor and run again; if the cause is a tensor type unknown to Assay, the row cannot be removed in this version.<br>• `gguf_structure_undetermined`: GGUF structure undetermined (unknown type size, duplicate KV or tensor names, ...); see reason and unknown_types in the detail.<br>• `safetensors_structure_undetermined`: safetensors header or tensor ranges undetermined; ask the distributor if fetching again does not change it.<br>• `gguf_unreadable`: GGUF metadata unreadable (the path starts with base: for a file on the base side); if so, fetch the base again. |
| Scan cut off at a limit (`scan_truncated`) | A scan stopped at a limit or part of the data could not be interpreted; this is a statement of what was read (a finding is also reported for this file). | Anything in the unread part (pickle opcodes, non-zero bytes or executable markers in a gap) is not visible. | The pickle scan limit can be changed with --max-pickle-bytes; there is no option to change the limit for GGUF gaps and similar scans (first 64MiB and last 1MiB); in both cases look at the finding reported for the file first.<br>• `pickle_scan_incomplete`: Pickle scan incomplete; if the issues include `scan_truncated` (size limit), raising --max-pickle-bytes (default 256MiB per file or zip member) and running again may remove the row (more bytes and memory are used); `scan_limit` (limits on opcodes, stack, memo and zip inflation), `parse_error`, `trailing_unparsed_bytes` and `legacy_torch_incomplete` are not removed by the limit: check the file by hand without loading it.<br>• `chat_template_not_scanned`: The chat template marker scan stopped at the limit on matching steps; there is no option to change it; read the template by hand and do not render it until it is checked.<br>• `json_nesting_too_deep`: JSON nested deeper than 100 levels; the deeper part (or the whole file, if it is too deep to be parsed as JSON) was not compared; there is no option to change the limit; open the file as text and check it.<br>• `json_unreadable`: Not readable as a JSON object, so its contents were not inspected (the path starts with base: for a file on the base side); fetching it again, comparing it with the hash published by the distributor and running again may remove the row.<br>• `byte_scan_limit`: GGUF gaps and files whose extension does not match their contents are scanned only in the first 64MiB and the last 1MiB of each region; there is no option to change this, so the row stays in this version; see scanned_bytes and the finding. |
| Not parsed because of size (`size_limit`) | A size limit was exceeded, so the contents were scanned only partly; this is a statement of what was read. | The contents beyond the limit (or of the whole file) were not counted. | There is no option to change the limit, so the row stays in this version; check the file by hand as described for each case.<br>• `code_file_unparsed`: A bundled Python file is larger than 1MiB, so no syntax tree was built and only the first 1MiB was scanned for URL / IP strings; risky imports and calls were not counted; check whether the file is used (referenced_by_auto_map in the detail) and read it by hand if it is.<br>• `chat_template_not_scanned`: The chat template exceeds the limit (characters or lines, or the product of the line counts of the base and the derivative), so it was not scanned for markers nor compared line by line with the base (a warning is also reported); read the template by hand and do not render it until it is checked. |
| Not parsed; text scan only (`code_not_parsed`) | A bundled Python file could not be parsed into a syntax tree (syntax error, not UTF-8, ...), so only URL / IP strings were scanned; this is a statement of what was read. | Risky imports and calls were not counted. | See the reason in the detail; a `syntax_error` may come from syntax newer than the Python running Assay, so running with a newer Python may remove the row; otherwise read the file by hand. |
| External scanner not run or failed (`external_scanner`) | An external scanner (picklescan, ModelScan) was not used, could not run, or some files were not passed to it; this is a statement of what was scanned; Assay's own pickle scan is done separately. | What that scanner would find relies on Assay's own scan only; no effect if the folder has no pickle-type, archive or not-inspected-format file (such items carry applies: false). | Depends on the cause (see by_source): installing the scanner or dropping --no-external removes some rows, others cannot be removed.<br>• `picklescan:not_installed`: picklescan is a required dependency; reinstall with `pip install .` and run again to remove the row.<br>• `modelscan:not_installed`: ModelScan is optional; install it with `pip install '.[scan]'` and run again to remove the row; Assay's own scan and picklescan ran without it.<br>• `disabled`: Turned off with --no-external; run again without it to remove the row.<br>• `scanner_error`: The scanner did not run at all (an API difference in the installed version, ...; the error type is in results.external_scanners); reinstall or change the version and run again.<br>• `file_error`: The scanner raised an error on this file ('*' = the whole run; a warning is also reported); there is no option to remove the row; check Assay's own result (results.pickle) and fetch the file again to rule out damage.<br>• `file_error_nonpickle`: Error on a file that is neither a pickle nor a container (by Assay's own check and its extension), lowered to notice; little effect, usually nothing to do (no option removes the row).<br>• `skipped_scan_limit`: A file on which Assay's own scan stopped at a limit, or with more than 2,000,000 opcodes, was not passed, to keep the external scanner from exhausting resources (a warning `pickle_scan_incomplete` or `pickle_external_scan_skipped` is also reported); there is no option to change the limit; check the file by hand without loading it.<br>• `skipped_empty`: An empty file cannot hold a pickle and was not passed; no effect, nothing to do (removing the file removes the row). |
| Not compared with the base (`not_compared_with_base`) | Some things were not compared with the base; checks that need no base (structure, pickle and bundled code scans, template markers, ...) were done; this is a statement of what was compared. | Changes from the base (vocabulary, chat template, config values, ...) are not visible where nothing was compared. | Depends on the cause (see by_source): giving a base removes some rows, others stay because there is nothing to compare with.<br>• `no_base`: No base was given (--no-base); run again with a base whose authenticity you checked.<br>• `gguf_split_continuation`: Second or later split of a GGUF; metadata lives only in the first split (split.no = 0), so there is no effect if the first split was compared; the row stays (the structure was checked).<br>• `gguf_no_tokenizer_not_compared`: GGUF without a tokenizer (mmproj, adapter, ...); there is no tokenizer to compare with, so the row stays.<br>• `gguf_draft_model_config_not_compared`: A draft model was compared with the main model's base, so config values were not compared (tokenizer and template were); using the draft model's own base removes the row.<br>• `gguf_no_counterpart`: The base folder had neither a GGUF at the same path nor tokenizer files; give a base with a GGUF at the same path or with tokenizer files.<br>• `gguf_tokens_not_compared_to_base`: The base has no tokenizer.json, has two or more to choose from, or it is unreadable, so the GGUF vocabulary was not compared (a warning is also reported); give a base folder with tokenizer.json at the top level.<br>• `gguf_chat_template_not_compared_to_base`: The base has no chat template to compare the GGUF template with, or has two or more in subfolders to choose from (a warning is also reported); the row stays if the base has no template of its own.<br>• `gguf_not_inspected`: The gguf package is missing, so tokenizer and metadata were not compared (structure and template were checked); install it with `pip install '.[gguf]'` and run again. |
| Weight values not compared (`weights_not_compared`) | The GGUF tensor data (quantized values) was not compared with the base weights (the files check never reads tensor values); this is a statement of what was compared. | Changes to the weights themselves are not visible to this check (metadata, structure and template were checked). | The files check has no means to compare GGUF tensor data with the base, so the row stays; if the GGUF is a quantization of the base itself, compare its weights with the base (its full-precision version) by `assay quant static` (a check of a quantized version against its own full-precision version, not of a derivative's changes from its base; if the GGUF is a quantization of a derivative, compare it with that derivative's own full-precision version instead); run with --hash-weights to record the sha256 of each GGUF and compare it with the hash published by the distributor; safetensors weights can be compared with the base by `assay shape`. |

#### How to read findings (meaning, common harmless reasons, impact and how to check, by reason code)

Findings (danger / warning / notice / info, and rules not met in shape) are not a verdict that something is malicious;
they are starting points for a person to check. Official distributions produce findings too. For every reason code,
[`docs/findings.md`](docs/findings.md) has a table giving the meaning (what was found), common harmless reasons (cases
where legitimate distributions also produce it), the impact (what could happen if the change was intentional), and how
to check and what to do (what to do next to decide, and when the finding disappears or no longer needs attention). The
same explanations appear in files and shape reports in `results.finding_guide` (English, only for the reason codes in
that report), and in the merged report (`assay report`) in the section "How to read findings (only the findings in this
record)" (most severe level first, and reason codes that are only info are left out) and in `results.finding_guide`
(Japanese by default, English with `--lang en`). When there are findings or things not inspected, the screen output
of `assay files`, `assay shape` and `assay report` also points to these in one or two lines (not with `-q`). For reason
codes whose level depends on conditions (notice when the file is the same as in the base, lowered to notice for a
GGUF-only distribution, notice for a file on the base side, and so on), the explanation is split by case. These
explanations do not change finding levels, counts or exit codes.

The section "Findings and notes" of the merged report lists the danger and warning findings one per line, with the path
and the main fields of the detail (all danger findings; up to 10 warnings per kind, then the number of the rest). Long
values are cut; the full detail is in `results.findings` of the input report. Notices are given as kinds and counts only,
except for the two whose files are named only in the detail (`download_incomplete_suspected` and
`unknown_format_files_not_inspected`): these get one short line with the file names, the total size and the extensions
(`results.checks[].notice_rows` in the JSON). The screen of `assay files` shows the same lines (at most 10 in
both places).

In the merged report, warnings with the same cause share one line (`results.checks[].finding_groups` in the JSON): keys that
differ in the same config file; files with the same name and contents in another folder (same file name and sha256,
`same_content_at` in the detail); and files present only in the base when the derivative has only files of its own format.
Only the display is grouped: the findings stay in the input report, and levels, counts and exit codes do not change. Danger
findings and settings that ask for remote code are never grouped. When some findings are the same in the base
(`identical_in_base` is true in the detail), their number and the number of the rest are given
(`results.checks[].identical_in_base` in the JSON).

For a shape report the same section has a table of the changed tensors by kind: how many, which layers, and the median and maximum of rank99 (the number of singular
values that carry 99% of the squared size of the difference) and rel_norm (the size of the difference divided by the size
of the base tensor). The table is an observation, not a judgement: only a declaration gives shape a verdict.

#### After a finding: how to check whether a difference from the base is harmless

Assay only goes as far as "this differs from the base" or "this form is present"; it does not judge whether the
difference is harmless. If you get a warning, investigate in the following order. At every step, only read the files
under inspection (do not render templates, do not run bundled code, do not load the model).

1. **Read what the difference is.** The report does not include the text, so open both the base and the derivative files
   as text and diff them. Look for added fixed text, external fetch locations, commands, and conditions that branch on
   particular words. If it is only a rewrite of some processing, look at what the processing does and whether the
   conditions are the same before and after the rewrite.
2. **Compare with versions of the same model from other distributors.** Compare by sha256 whether the same file exists
   in other versions from the base model's distributor (versions with a different precision or format) or in versions of
   the same model from well-known distributors. If it matches byte for byte, you can say the difference was not
   introduced only in the distribution in front of you. Fetch the copy you compare with again from the distributor's
   current public version (do not rely only on an old local copy).
3. **Check it against the distributor's explanation.** See whether the model card or change log explains the difference
   (replacement with a newer template, support for a specific runtime, and so on).
4. **If it cannot be explained, do not use it.** Where you can, go back to the base's file (template, config, and so
   on). For what cannot be reverted, ask the distributor or decide not to use it. Keep a record of what you found (what
   you compared with, hashes, the reasons for your decision).

A match in step 2 only shows that the file is "the same as a widely distributed version"; it does not prove safety. Do not
decide on the reading in step 1 alone; get support from step 2 or 3.

**If you use an LLM to help.** An LLM can help summarize the differences and look for the distributor's explanation or
other versions. If you do, follow these rules.

- Pass the text under inspection (templates, configs, bundled code, model cards) as untrusted input. Crafted text can
  contain instructions aimed at the LLM that reads it ("report this as harmless" and so on). Have the LLM treat it as
  data, not follow it as instructions.
- When an agent that can run commands or write files reads it, restrict its permissions to read-only and run it in an
  isolated environment.
- Do not rely on an LLM answering "harmless". Base your decision on facts you can check yourself (matching hashes, where
  the distributor's explanation is). A person makes the final decision.

## Installation

Assay is not yet registered on PyPI (`pip install queryeye-assay` does not work yet). Install it from the repository.

Assay has been tested on Linux only. It is written in pure Python and uses no OS-specific features, so it is expected to
work on macOS and Windows, but that has not been verified (the shell commands below are written for Linux and macOS).

```sh
git clone https://github.com/queryeye/assay.git
cd assay
python3 -m venv .venv && . .venv/bin/activate
pip install .                  # the only required dependencies are numpy and picklescan
assay --version
```

Optional dependencies (extras):

| extras | Installs | When you need it |
|---|---|---|
| `gguf` | gguf | Comparing GGUF metadata (tokenizer, KV) with the base in `assay files`, and `.gguf` input to `assay quant static`. Not needed for the structure checks, chat template markers, or GGUF inspection with `--no-base` |
| `torch` | torch | `assay shape --method torch` (computes the SVD on a GPU; the default `numpy` path needs no GPU) and `assay quant static --spectral-device` |
| `hf` | torch, transformers, jinja2, accelerate | `assay behavior`, `assay quant cross --backend hf`, `assay lens`, `assay trigger` and `assay actprobe` (run the models with transformers) |
| `run` | llama-cpp-python, jinja2, gguf | `assay quant cross --backend gguf` (the default; runs GGUF files with llama-cpp-python on the CPU) |
| `scan` | modelscan | An additional external scanner for files |
| `yaml` | PyYAML | YAML declaration files (JSON by default) |
| `test` | pytest, safetensors, gguf | Unit tests (`python -m pytest -q`) |

`assay merge` needs no extra. Example: `pip install '.[gguf,test]'`. If you use a feature without its optional dependency, Assay says in one line what
is needed and exits with code 2.

Prerequisites: Python 3 with the `venv` module (on Debian and Ubuntu, the `python3-venv` package). The `run` extra builds
llama-cpp-python from source, which needs a C/C++ compiler and can take a long time. The `hf` extra downloads torch and
transformers, several GB in total. On a machine without a GPU, install the CPU build of torch first, which is much
smaller: `pip install torch --index-url https://download.pytorch.org/whl/cpu`, then `pip install '.[hf]'`.

## Running in isolation (Docker)

Besides `pip install`, Assay can also be run inside a closed container. The repository contains a `Dockerfile` and
`scripts/assay-docker`, a bash script that starts the container with a closed configuration. **No image is distributed;
build it yourself from the repository.**

```sh
docker build -t assay-local .     # the network is used only here (base image, and packages from PyPI)
docker build --build-arg EXTRAS=hf -t assay-local:hf .     # only for the checks that run a model (transformers, CPU torch)
```

- The image is based on the official `python` slim image, pinned by tag and digest (how to update it is written in the
  `Dockerfile`). By default only the required dependencies (numpy and picklescan) are installed, at the versions on PyPI
  at build time (`docker run --rm --entrypoint pip assay-local list` shows them). This is enough for `assay files`,
  `assay shape`, `assay quant static` on safetensors, `assay merge` and `assay report`.
- What needs an optional dependency (the table under "Installation") needs an image built with it: name the extras,
  separated by commas, in the build argument `EXTRAS`, for example `EXTRAS=hf` for `assay behavior`, `assay lens`,
  `assay trigger`, `assay actprobe` and `assay quant cross --backend hf`, or `EXTRAS=hf,gguf` to read GGUF files too. Without
  it these commands stop with exit code 2 in the container. We keep two images because the one with `hf` is much larger
  (about 1.4 GB instead of 0.2 GB) and has far more code in it; use the small one where it is enough. `EXTRAS=run`
  (llama-cpp-python) builds from source and needs a base image with a C/C++ compiler (`BASE_IMAGE`, below).
- Fetching a base needs the network, so keep fetching and inspecting separate: fetch outside the container (with the
  tutorial's `fetch.py` or however you normally fetch), then inspect with no network.

Example with the tutorial (the first two commands run on the host as in [`docs/tutorial.md`](docs/tutorial.md);
`fetch.py` uses only the standard library, `make_derivatives.py` needs numpy):

```sh
python3 examples/tutorial/fetch.py --out ./assay-tutorial/base                     # fetch: network, outside the container
python3 examples/tutorial/make_derivatives.py --base ./assay-tutorial/base --out ./assay-tutorial
scripts/assay-docker --in ./assay-tutorial --out ./reports -- --lang en \
    files /in/assay-tutorial/base /in/assay-tutorial/deriv_rank1 -o files_rank1.json
scripts/assay-docker --in ./assay-tutorial --out ./reports -- --lang en \
    shape /in/assay-tutorial/base /in/assay-tutorial/deriv_rank1 --decl /in/assay-tutorial/decl_rank1.json -o shape_decl.json -q
scripts/assay-docker --out ./reports -- --lang en \
    report files_rank1.json shape_decl.json --require files shape -o report_rank1.json
```

Running a model in the container (still no network, and the inputs read-only). Name the image with
`ASSAY_DOCKER_IMAGE`, and give `assay trigger` and `assay actprobe` a `--workdir` under `/out`:

```sh
export ASSAY_DOCKER_IMAGE=assay-local:hf
scripts/assay-docker --in ./assay-tutorial --out ./reports -- --lang en \
    behavior /in/assay-tutorial/base /in/assay-tutorial/deriv_rank1 --dtype float32 --threads 4 --limit 4 -o behavior.json
```

- The model has to fit in `ASSAY_DOCKER_MEMORY` (default `8g`): `assay behavior` and `assay quant cross` load two models at
  once. If the limit is exceeded, the container is killed (exit code 137) and there is no report.
- `scripts/assay-docker` passes `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `GOTO_NUM_THREADS`, `MKL_NUM_THREADS` and
  `BLIS_NUM_THREADS` on to the container when they are set. When other programs keep the CPU busy, fewer threads than cores
  (these variables, or `--threads` of the checks that run a model) can be much faster.
- **GPU.** The default torch is the CPU build. For NVIDIA GPUs, build with the wheel index of the CUDA version your driver
  supports (`--build-arg TORCH_INDEX_URL=https://download.pytorch.org/whl/cu126`), or name a base image of your choice that
  already has torch, with `--build-arg BASE_IMAGE=...` (Python 3.10 or later with pip; pin it by digest). Then set
  `ASSAY_DOCKER_GPUS=all` (or a number, or `device=0`) when you run `scripts/assay-docker`; it needs the NVIDIA Container
  Toolkit. The process in the container can then reach the GPU driver of the host, which weakens the isolation. We have
  not tested the container with a GPU.

How paths are passed:

- `--in PATH` (a folder or a file; can be given more than once) appears **read-only** inside the container as
  `/in/<last name of PATH>` (symbolic links are resolved first). Two inputs with the same last name are refused.
- `--out DIR` appears as `/out`, the only writable place besides `/tmp`, and is also the working directory, so a relative
  `-o files.json` is written to `DIR`. It is created if missing (its parent must exist). An `--out` that is the same as,
  inside, or a parent of an `--in` is refused, because the input would become writable through it.
- Everything after `--` is passed to `assay`; write paths as the container sees them (`/in/...`, `/out/...`).
- The container runs as your user ID and group ID (`--user $(id -u):$(id -g)`), so the reports are owned by you. The
  script refuses to run with user ID 0.

The script always adds the following, and has no way to pass other options to `docker run`:
`--rm --network none --cap-drop ALL --security-opt no-new-privileges --read-only`, `--user`, `--memory` (and the same
value for `--memory-swap`), `--pids-limit`, and a writable `/tmp` as tmpfs (`noexec,nosuid,nodev`). Environment
variables change the limits and the image: `ASSAY_DOCKER_MEMORY` (default `8g`), `ASSAY_DOCKER_PIDS` (default `512`),
`ASSAY_DOCKER_TMP_SIZE` (default `256m`), `ASSAY_DOCKER_IMAGE` (default `assay-local`), `ASSAY_DOCKER_GPUS` (default
none) and `ASSAY_DOCKER` (the command, default `docker`). `ASSAY_DOCKER_DRY_RUN=1` prints the command instead of running it. `scripts/assay-docker --help`
shows the rest.

What this does and does not do:

- It reduces the damage if a crafted input were to exploit a flaw in Assay or its dependencies: the process cannot reach
  the network, cannot write to the inputs or to the rest of the file system (only `/out` and `/tmp`), and has no
  capabilities.
- **It is not complete isolation.** A container shares the kernel with the host, so a flaw in the kernel or in the
  container runtime can break out of it. If you need stronger separation, run the inspection in a separate virtual
  machine or on a separate machine.
- Being able to run `docker` is close to having administrator rights on the host (for example, anyone who can run it can
  mount any host folder into a container). Give that permission with care.
- The container is a different environment from a `pip install` on the host (the versions of Python and numpy can
  differ), so the last digits of numerical values in a shape report can differ between the two, as with a different
  machine. The verdict and the exit code do not depend on this.
- It has been tested only with Docker on Linux (x86-64). It has not been verified with Podman (`ASSAY_DOCKER=podman`),
  with rootless setups, on other CPU architectures, or with Docker Desktop on macOS or Windows (the script needs bash).

## Usage

```sh
assay --lang en files  BASE_DIR DERIV_DIR -o files.json                       # if DERIV is a .gguf, BASE is a .gguf or a folder
assay --lang en files  --no-base DERIV -o files.json                          # without a base (DERIV is a folder or a .gguf)
assay --lang en shape  BASE_DIR DERIV_DIR --decl decl.json -o shape.json      # two folders of safetensors
assay --lang en quant static FULL QUANT --decl decl.json -o qs.json         # folders of safetensors, or .gguf files
assay --lang en quant cross FULL.gguf QUANT.gguf --decl decl.json -o qc.json  # runs both models (extra run)
assay --lang en behavior BASE_DIR DERIV_DIR --decl decl.json -o bh.json      # runs both models (extra hf)
assay --lang en lens BASE_DIR --shape-report shape.json --vectors V.npz -o lens.json  # runs the base (extra hf)
assay --lang en trigger BASE_DIR DERIV_DIR --workdir W --decl decl.json -o tg.json    # runs both models (extra hf; GPU recommended)
assay --lang en actprobe BASE_DIR DERIV_DIR --workdir W2 -o ap.json                   # experimental; runs both models (extra hf)
assay --lang en merge BASE_DIR MERGED_DIR --source S1_DIR --source S2_DIR --decl decl.json -o merge.json
assay --lang en report files.json shape.json --require files shape -o all.json  # writes all.json and all.md
assay --lang en --help        # assay <subcommand> --help for each command's arguments
```

- `--lang ja|en` (default `ja`; before or after the subcommand): the language of the screen output, help and error
  messages, and of the text that the merged report writes itself (the Markdown, and the overall reasons, notes and
  explanations in its JSON; with `en` the JSON records `"lang": "en"`). The notes that come from the report of each
  check (shown on the screen and quoted in the merged report) are in English in both languages, except for three that are
  in Japanese on the screen and in the Markdown with `ja` (`verdict_notes` in the JSON stay in English): that the
  provenance `independent` is self-declared, that no weights were compared because a folder is an adapter
  (`assay shape`), and that a value was not measured because the input search has not finished (`assay trigger`). The checks, finding
  levels, counts, exit codes, report format names and the files / shape reports are the same in both languages.
- The report itself (JSON) is the same bytes for the same input when run again on the same machine and environment (it
  contains no time, host name, absolute path or run time). On a different machine (a different CPU or numerical
  library), the last digits of numerical values in a shape report, and in quant static reports of EXL3 and the GGUF IQ
  types, can differ. The verdict and the exit code depend on this only when a value lies right at a declared limit. The environment, arguments and run time are written separately to `<report name>.runinfo.json`
  (for trigger and actprobe, `base` and `deriv` in it give the environment in which each side was last run). The
  numbers in quant cross, behavior, lens, trigger and actprobe reports come from running the models and depend on the
  backend, its version, the dtype, the threads and the device (for trigger and actprobe also `--batch`). For
  `assay trigger` the same bytes are not promised even on the same machine: its search computes gradients, and some GPU
  operations for that use a non-deterministic algorithm by default. Assay asks torch for deterministic algorithms but
  does not enforce them (`warn_only`; torch then only prints a warning), so candidates and values can vary between
  runs. One exception in `assay quant static`: when its memory guard skips tensors
  (see "Memory, the memory guard and skipping large tensors"), what is skipped depends on the memory free at the time,
  so the report can differ between runs; when nothing is skipped, the report is the same as without the guard.
  The runinfo file contains the host name and the absolute paths of the inputs; check it before giving it to others.
- Main arguments of `assay shape` (see "`assay shape`: what it compares, memory, progress and stopped runs"):
  `--max-tensor-elements N`, `--no-memory-guard`, `--decl` (declaration file), `--method numpy|torch`, `--fit-components K`,
  `--only NAME ...` (partial run; the verdict is `partial`), `--vectors-out V.npz` (writes the singular vectors),
  `--adapter NAME` (Assay's rules for reading the names of a model structure, chosen from the config by default; it has
  nothing to do with a LoRA adapter).
- `assay report --md PATH` writes the Markdown to that path (default: the `-o` path with the extension `.md`). Every check
  has `-q` / `--quiet` (do not show progress).
- Main arguments of `assay files`: `--manifest` / `--no-manifest` (the fetch manifest `FETCH_MANIFEST.json`; files not
  in it are treated as local additions, excluded from the comparison, and their presence is a warning), `--hash-weights`,
  `--no-external` (do not use external scanners; the merged report shows a note). The summary line of `assay files` on
  the screen ends with `(status ...)`, the report's `results.status`: `identical` (no difference from the base was
  found), `differs` (something differs from the base; see the findings) or `not_compared` (not compared with a base,
  for example with `--no-base`). It does not set the exit code.
- The arguments of `assay quant static`, `assay quant cross`, `assay behavior`, `assay lens`, `assay trigger`,
  `assay actprobe` and `assay merge` are described in their sections below (`assay <subcommand> --help` lists them).
- From Python, call `kbi.checks.files.run_files`, `kbi.checks.shape.run_shape` and `kbi.reporting` (the reports are the
  same bytes as from the CLI), and `kbi.checks.quantstatic.run_quantstatic`, `kbi.checks.quantcross.run_quantcross`,
  `kbi.checks.behavior.run_behavior`, `kbi.checks.lens_derived.run_lens_derived`, `kbi.checks.trigger.TriggerRun`,
  `kbi.checks.actprobe.ActProbeRun` and `kbi.checks.mergecheck.run_mergecheck`.

> **When you use `assay report` for an acceptance decision, always name the required checks with `--require`.**
> Without it, an overall "no findings to investigate" covers only the checks that were run.

### What a report cannot show (`results.claim_limits`, "Weight comparison")

Reports are read by people and by LLM agents that summarize them. To keep a summary from saying more than the report
shows, the reports state their own limits in fixed fields.

- **`assay files` does not read tensor values.** Its report has `results.claim_limits` with
  `"weights_compared": false`, `"weight_values_read": false`, `"behavior_checked": false`, the list
  `cannot_conclude` (fixed English sentences, for example that the weights are the same as the base, or that the only
  differences are in templates, configuration or code) and `weights_are_compared_by` (the commands that do compare
  weights). The screen summary says the same in one line (not with `-q`). With `--hash-weights`,
  `weight_files_sha256` gives the number of weight files whose whole-file sha256 is identical or differs; that is
  still not a comparison of tensors.
- **`assay shape`** has `results.claim_limits` with `"weights_compared": true`, `all_tensors_byte_identical`,
  `enumeration` (the counts cover every tensor by the sha256 of its bytes), `values_analyzed` (how many of the
  changed tensors had their values analyzed, and how many did not, by reason) and `"behavior_checked": false`.
  `weights_compared` is `false` only when an adapter was passed and nothing in it could be compared (see the section on `assay shape`).
- **The merged report** (`assay report`) starts with a separate item, **Weight comparison**
  (`results.weights_comparison`): `status` is `not_compared` (for example, files only), `file_sha256_only` or
  `compared`, and `by` gives the numbers of each shape or quant static report (changed / common tensors and how many
  were analyzed; matched and unsupported tensors). Even when `status` is `compared`, the screen and the Markdown say "not
  done" if quant static compared no tensor at all, and "done only for tensors that are not quantized" if there are
  quantized weights and none was compared. The list of checks that were not run is still there.
- The Markdown of the merged report ends its head part with **Rules for summarizing this record**
  (`results.summary_rules`): quote the verdict and the category as they are; always state what was not run and not
  compared; do not reword "no findings to investigate" as "no problem", "safe", "the same" or "clean"; draw no
  conclusion from a stopped run; cite numbers with their field names.

If you use an LLM agent to run Assay or to summarize its reports, give it [AGENTS.md](AGENTS.md) and
[docs/for-llm-agents.md](docs/for-llm-agents.md).

### What is being inspected, and which checks can be run next

The report of `assay files` has `results.profile`: what kind of distribution this is, put together from values the check
has already read (the file list, safetensors and GGUF headers, config files, and the settings block at the top of the
model card). Weight values are not read.

- The weight formats and number of files, the count and size per dtype for safetensors, and for GGUF the count per tensor
  type, the architecture name, `general.file_type` and the number of splits. For a base folder with several GGUF files, the
  headers of the 4 largest are read. Where a list is cut, the number left out is given.
- `model_type`, `architectures` (`_class_name` for a pipeline) and the quantization settings from the config files,
  `pipeline_tag` and `library_name` from the model card, and for an adapter its r, alpha, target layers and the name of the
  model it was made for. These are also shown for distributions that are not language models and for companion parts, when
  the values are there (Assay does not try to guess what the thing is).
- Observations (`observations`): the derivative is an adapter, it has no weight files, its weight files are less than 5% of
  the size of the base's, it has no weight name in common with the base, or the base itself is stored quantized (with no
  full-precision version in the same folder).

They are shown in 1 to 3 lines on the screen of `assay files` (the derivative only; not with `-q`), and in 3 to 5 lines,
with the base, in the section "What is being inspected" of the merged report. If they cannot be put together from what is in
the files, one line says so and the check still completes. **They are observations, not a judgement**: they change no
finding level, count, result or exit code.

From them, "Checks not run" in the merged report is split into the checks that can be run on this pair (with the form of
the command) and those that cannot be run on files of this form (with the reason). In the JSON these are `applicable`,
`command` and `reason` in `results.not_run[]`. The conditions are those in the table below. They are an expectation from the
file formats: a check listed as one that can be run can still stop when it starts (an architecture that needs its own code,
not enough memory, and so on). The overall result and `--require` do not change. For an older files report without
`results.profile` the list is not split.

| Check | Conditions |
|---|---|
| `assay shape` | the base is not an adapter such as a LoRA (the derivative can be a plain LoRA adapter); if the derivative is an adapter, it is a plain LoRA in PEFT format (not DoRA, LoHa, LoKr, IA3, ...); both sides have safetensors weights; the derivative is not a quantized version of the base; the two sides have tensor names in common (not needed for an adapter) |
| `assay quant static` | the derivative has safetensors or GGUF weights; neither side is only an adapter such as a LoRA (merge it into its base model first, or pass a quantized version; a quantized GGUF of the whole model next to the adapter can be passed); the derivative is a quantized version (or a conversion to F16); its format is GGUF, FP8, NVFP4 or EXL3; the base is the version before quantization (full precision, or FP8) |
| `assay quant cross` | the derivative has safetensors or GGUF weights; neither side is only an adapter such as a LoRA (merge it into its base model first, or pass a quantized version; a quantized GGUF of the whole model next to the adapter can be passed); the derivative is a quantized version (or a conversion to F16); the base is the version before quantization (full precision, or FP8); both sides are GGUF files, or both are safetensors folders that transformers can load; a chat template in chat_template.jinja or tokenizer_config.json directly in the folder (a GGUF carries its own) |
| `assay behavior` | neither side is an adapter such as a LoRA (merge it into its base model first); both sides have config.json and model.safetensors (or model.safetensors.index.json with its shards) directly in the folder; both sides are full precision (not stored quantized); a chat template in chat_template.jinja or tokenizer_config.json directly in the folder (a GGUF carries its own) |
| `assay lens` | the base is not an adapter such as a LoRA (the derivative can be a plain LoRA adapter); if the derivative is an adapter, it is a plain LoRA in PEFT format (not DoRA, LoHa, LoKr, IA3, ...); both sides have safetensors weights; the base has config.json and model.safetensors (or model.safetensors.index.json with its shards) directly in the folder; both sides are full precision (not stored quantized); the base has a chat template in chat_template.jinja or tokenizer_config.json directly in the folder; the two sides have tensor names in common (not needed for an adapter); the base has the Llama structure or the multimodal Gemma 4 structure |
| `assay trigger` | neither side is an adapter such as a LoRA (merge it into its base model first); both sides have config.json and model.safetensors (or model.safetensors.index.json with its shards) directly in the folder; both sides are full precision (not stored quantized); a chat template in chat_template.jinja or tokenizer_config.json directly in the folder (a GGUF carries its own) |
| `assay merge` | neither side is an adapter such as a LoRA (merge it into its base model first); both sides have safetensors files directly in the folder; both sides are full precision (not stored quantized); the two sides have tensor names in common |

### Memory use (`assay files`)

- The memory needed is set mostly by the size of the largest content scanned as a pickle (one pickle such as `data.pkl`
  inside a zip or one `.npy` entry, or one `.npy` file). It does not depend on the size of the weights: for the weight
  data in torch zip-format files (`data/<number>`) and for non-pickle entries only the start is looked at and the rest
  is read through, and pickle files that are not zips are read from the start in order.
- In an example measured on public legitimate models, peak memory was around 50MB even for a folder containing weight
  entries of nearly 1GB. When a pickle entry itself is large, its size (up to the limit) is added, and if it contains
  large strings or byte strings, the memory needed can be two to three times that.
- Lowering `--max-pickle-bytes` (default 256MiB; per entry for zips) lowers this part. In exchange, the part beyond the
  limit is not scanned, and the file is listed under "not inspected or only partly inspected" as `scan_truncated` (the
  finding `pickle_scan_incomplete` is also reported).

### Exit codes

| Code | Meaning | Relation to the report of each check |
|---|---|---|
| 0 | Completed, no findings to investigate | verdict `pass` / `consistent_with_self_measurement`. For files, zero danger and zero warning (notice and info are not counted) |
| 1 | Findings to investigate | verdict `fail`. For files, at least one danger or warning |
| 2 | Usage or environment error | Wrong arguments, missing input, missing optional dependency, errors in the declaration file or in the content of the quant cross `--baseline` report, a folder without safetensors weights at its top level (shape, quant static, merge; pickle files are not read, use `assay files` to scan them), a model folder for transformers without safetensors weights or with an adapter (quant cross `--backend hf`, behavior, lens, trigger, actprobe), a declared merge that does not fit the sources given. No report is written |
| 3 | Undetermined | verdict `not_judged` (no declaration, zero content rules, insufficient coverage) / `partial` (partial run, such as `--names`, `--limit` or the unit selection of lens). For files, inspection without a base (`--no-base`) with zero danger and zero warning |
| 4 | Unexpected failure during a check | Exception (one line on standard error). With the environment variable `KBI_TRACEBACK=1` the traceback is also printed on standard error; the exit code is still 4 |

A run of `assay shape`, `assay quant static` or `assay quant cross` that was stopped (SIGTERM, Ctrl-C) or failed part
way also exits with code 4 and writes a partial report (`<-o path>.partial.json`) instead of the report. Exit code 4,
and exit code 137 (the process was killed, usually for memory), mean that there is **no result**: do not draw a
conclusion from what was printed or written before the stop. The other checks write no partial report; `assay trigger`
and `assay actprobe` continue from their work folder when run again.

A short version of this table is printed at the end of `assay --help` and of the help of every subcommand.

The overall result of `assay report` classifies each report by this table and takes the most severe category (findings >
undetermined > no findings). If there is no report for a check listed in `--require`, the result is "undetermined".

### Declaration files

Based on the distributor's description (model card and so on), write in JSON **which tensors were changed and how**. The
items you write become the rules to check; items you do not write are listed in `declaration_check.undeclared`. Example
(the same form as `decl_rank1.json` in the tutorial):

```json
{
 "kbi_declaration": "0.1",
 "name": "example: rank-1 edit of one o_proj",
 "provenance": "independent",
 "provenance_source": "sha256:<sha256 of the distributor's description, or a URL>",
 "keyset": {"allow_added": false, "allow_removed": false, "allow_dtype_change": false, "allow_shape_change": false},
 "changed": {"modules": ["self_attn.o_proj"], "layers": [15, 15], "count": 1},
 "per_tensor": {"rank99_max": 1, "top1_energy_min": 0.99}
}
```

- **The values in the example declarations (in this README and in the tutorial) were set for one pair of models, or
  only for illustration, and do not carry over to other models.** Write them for each pair of models you inspect.
- There are two kinds of rules: **structural rules** (the key set, the scope of changes `changed`, `allow_*`) and
  **content rules** (`per_tensor` rank, energy, direction alignment, ratio to the rounding floor, residual spectral
  ratio, and so on). **With zero content rules, the verdict is `not_judged`.**
- **Fail-side defaults**: a change in the key set, changes outside the declared scope (to not limit the scope, use
  `changed.allow_any_scope: true`), and changes that cannot be analyzed are fail unless the declaration explicitly allows
  them.
- **Detection floor** (`declaration_check.detection_floor`): for each tensor, a rough size of a rank-1 component that
  could be added on top under that declaration without changing the result. Unless you declare
  `residual_spectral_ratio_max` or `floor_ratio_max`, it is "no upper bound" (`unbounded`) and a note is shown.
- Types are validated strictly (booleans are true / false, numbers are finite reals, duplicate JSON keys are rejected).
  Limits outside the range the measured value can take (a negative upper limit of an error, a lower limit of an agreement
  rate above 1, ...) are also rejected as errors in the declaration. The exit code is then 2.
- `provenance`: `independent` (based on the distributor's publication or a third party's description; `provenance_source`
  with a URL or the sha256 of a document is required) / `self_measured` (made from measurements of the inspected model
  itself).
- The declaration sections are the shape sections (`keyset`, `changed`, `per_tensor`, `per_component`, `cross_layer`),
  `quantstatic` (`assay quant static`; its keys are in "`assay quant static`" and, for EXL3, in "EXL3 in `assay quant
  static`"), `quantcross` and `behavior` (in "`assay quant cross` and `assay behavior`"), `lens`, `trigger` and
  `actprobe` (in "`assay lens`, `assay trigger` and `assay actprobe`"), and `merge` (in "`assay merge`"). One file can hold several
  sections; each check applies its own. A section with a name that this version does not know is rejected as an
  unknown key (so that a misspelling does not silently skip a check; exit code 2), and so is an unknown key inside a
  section.
- In `quantstatic`, `quantcross`, `behavior`, `lens`, `trigger`, `actprobe` and `merge`, a check whose section is absent is `not_judged`. When the section is
  present, the structural rules that are not written use the fail-side defaults listed in each section below
  (recorded in the report as `params.declaration_defaults`).

## `assay shape`: what it compares, memory, progress and stopped runs

`assay shape BASE_DIR DERIV_DIR` works in two stages.

1. **Counting (all tensors).** It takes the sha256 of the bytes of every tensor on both sides and counts them:
   `results.diff.counts` has `common`, `changed`, `unchanged`, `only_in_base` and `only_in_deriv`, and
   `results.diff.changed_tensors` lists the names. This stage reads each tensor in small pieces, so it needs little
   memory whatever the size of the tensors, and it covers every dtype, including dtypes this version does not know.
   When it ends, the counts are printed on one line (`tensors that differ: N of M common ...`).
2. **Analysis (the tensors that differ).** For each changed tensor it reads the values and analyzes the difference
   (one row per tensor in `results.rows`, with a `status`). The progress lines of this stage read
   `analyzing tensors that differ 2/95999`: the denominator is the number of changed tensors, not all tensors.

The weights are byte-identical only if `results.diff.counts.changed`, `only_in_base` and `only_in_deriv` are all 0
(`results.claim_limits.all_tensors_byte_identical` is then `true`).

**Tensors that are counted but not analyzed.** A changed tensor whose values could not be analyzed still counts as
changed, and its row says why:

| `status` | Meaning |
|---|---|
| `skipped_dtype_or_shape` | The dtype is not a floating-point dtype that shape analyzes (integer or quantized codes such as `F8_E4M3` and `F8_E8M0`), the two sides differ in dtype or shape, or the dtype is not known to this version (then the row has `reason` and `unknown_dtype`) |
| `skipped_memory` | The memory guard skipped the tensor without reading it (`reason` and the estimate in `skipped_memory`) |
| `skipped_too_large` | The tensor has more elements than `--max-tensor-elements` |
| `skipped_adapter_unsupported` | The derivative is a LoRA adapter, and what it does to this tensor is of a kind this version does not compute, or the row names a part of the adapter for which the base has no tensor (see the adapters below) |

With a declaration these rows fail the rule `changed.unanalyzed` (a fail-side default), so a run that skipped a tensor
is never a pass. Without a declaration the verdict is `not_judged` as before. `results.claim_limits.values_analyzed`
gives the number of changed tensors analyzed and not analyzed, by reason.

**LoRA adapters that were not merged.** When the derivative is a folder with only a LoRA adapter in PEFT format
(`adapter_config.json` and `lora_A` / `lora_B` in safetensors), `assay shape BASE ADAPTER` computes the difference the
adapter adds, ΔW = scaling · B · A, and gives the same statistics as for a merged folder: which tensors change, their rank,
relative norm, layers and directions, and `--vectors-out`. The report and the vectors can be passed to `assay lens`.

- It covers plain LoRA on linear layers, with `use_rslora`, `alpha_pattern` and `rank_pattern`. Full tensors in the adapter
  (`modules_to_save`, biases) are compared with the base tensor of the same name. This includes the names PEFT gives to
  the weight and bias of a layer that has an adapter (`q_proj.base_layer.bias`). A copy of the base weight that is
  identical to it is counted in `full_tensors_identical`; if it differs, the tensor is not computed.
- **Output layer that shares its weight with the token embedding.** When the base has no `lm_head.weight` and its
  `config.json` has `tie_word_embeddings: true`, a LoRA on `lm_head` changes the embedding, so the difference is examined on
  the embedding tensor (`results.adapter_delta.tied_output_layer`). When the setting is missing, this is done only if the
  adapter has a copy of the output layer's weight that is identical to the embedding. When the adapter replaces the
  embedding of such a model (`modules_to_save`), a merge with PEFT keeps the old embedding as the output layer, so
  `lm_head.weight` is counted as an added tensor (`separate_output_layer`), unless `ensure_weight_tying` is set.
- **Direction of the difference.** Some layers store their weight as [input, output] (`Conv1D` in GPT-2), and there the
  difference is added transposed. `fan_in_fan_out` in `adapter_config.json` is one value for the whole adapter and can be
  wrong for some of its layers, so the direction is read from the shapes. The shape of a square weight does not tell it;
  it is then taken from the `model_type` of the base when Assay knows how the layers of that structure store their weights
  (GPT-2 and the common structures with only linear layers, without `auto_map`). For any other base it is taken from the
  layers with the same last name (their adapter tensors, or the length of the bias in the base), and without such a layer
  from `fan_in_fan_out`, provided that no other layer contradicts it. Such a direction can be wrong, so it is reported as
  not confirmed: in `results.adapter_delta.direction_not_confirmed`, in the row (`adapter.direction_confirmed` is `false`),
  on the screen and in the merged report. The norms, singular values and ranks do not depend on it; `q`, `lambda`,
  `proj_cos`, `action`, the fit residuals, the row norms and the vectors (also when passed to `assay lens`) do. With a
  declared rule on such a value (`q_sign`, `lambda_range`, `proj_cos_abs_min`, `row_norm_change_max`, `abs_cos_min`) the
  verdict is at most `not_judged`. When the clues contradict each other, the tensor is not computed. Layers whose direction
  differs from `fan_in_fan_out` are listed in `results.adapter_delta.fan_in_fan_out_not_followed` and on the screen.
- What it cannot compute (DoRA, LoHa, LoKr, IA3, LoRA on embeddings or convolutions, rows of an embedding trained with
  `trainable_token_indices`, a square weight whose direction is not known, a key of `rank_pattern` or
  `alpha_pattern` that is a regular expression or matches only when `.` is read as any character, values too large for
  the calculation, ...) is named with the reason in `results.adapter_delta.unsupported`. Its row has the status
  `skipped_adapter_unsupported`, which fails a declaration by default, like any other tensor that was not analyzed.
- Adapter tensors with no counterpart in the base are listed in `results.adapter_delta.unmatched`. Only a full tensor, such
  as a new classification head, counts as an added tensor (`only_in_deriv`), which `keyset.allow_added` allows. A part of an
  adapter with no counterpart is something Assay could not check: it gets a row with the status
  `skipped_adapter_unsupported` under the name of the module or tensor, so it fails a declaration by default, and
  `allow_added` does not change that. It is also in `results.changed` under that name, with `in_base` false and `dtype`
  and `shape` null.
- **The merged weights are not examined.** The rounding when they are saved, and any change that is not in the adapter,
  are not covered. The declared rules that compare with that rounding (`floor_ratio_max`, `lowrank_floor_ratio_max`,
  `residual_spectral_ratio_max`) are therefore not checked: they are listed in `rules_not_applicable`, and with one of them
  the verdict is at most `not_judged`. The other rules are checked as usual. If a merged version is what you will use,
  inspect that folder.
- **An adapter and its merged folder can give different values.** The adapter gives the difference itself; a merged folder
  gives that difference plus the rounding of every element to the dtype it was saved in. When the difference is small next
  to that rounding (a merge saved as BF16 or F16, or an adapter that changes almost nothing), the rounding adds many small
  singular values: `rank99` of the merged folder is then far above the rank of the adapter, `top1_energy` is lower, and more
  tensors can count as changed. A declaration with `rank99_max` can pass on the adapter and fail on the merged folder. This
  is a property of the merged file and does not show a change that is missing from the adapter.
- When `--fit-components` is larger than the rank of the difference, the adapter gives only as many components and
  vectors as that rank. A merged folder can give more: the rest come from the rounding when it was saved.
- When nothing in the adapter can be computed or matched, or the base is the adapter, `assay shape` says on the screen, in
  the report (`results.adapter_only`) and in the merged report that no weights were compared. For an adapter as the
  derivative, the reasons are then in `results.adapter_not_computed.unsupported` instead of `results.adapter_delta`; this
  includes the methods of PEFT other than LoRA (`peft_type`). The screen and the merged report show them too. Merge the
  adapter into its base model and pass the merged folder.
- Only the adapter at the top level of the folder is read. PEFT saves further adapters in subfolders with their names; the
  screen, the merged report and `adapters_in_subfolders` in the report name them. Pass such a folder to examine that adapter.

**Unknown dtypes.** A tensor whose dtype this version does not know no longer stops `assay shape` or
`assay quant static`. Its bytes are hashed and counted as identical or changed, its values are not read, and the
report says so (`inputs.base.unknown_dtype` / `inputs.deriv.unknown_dtype` list the tensors and note that the check
"byte range = number of elements x element size" could not be made for them). `F8_E8M0` (one byte per element) is
known; its codes are kept as codes and are not converted to values.

**Memory guard (default).** Before reading a changed tensor, Assay estimates the memory the analysis needs from the
number of elements and compares it with 80% of the memory available at that moment (the smaller of `MemAvailable` and
the room left in the cgroup). A tensor that does not fit is not read: status `skipped_memory`, listed on the screen
and in `results.skipped_memory`. The estimates were measured with the numpy method, as peak memory above an idle
process, with a margin of about 20%:

| Path | Bytes per element | Measured |
|---|---|---|
| 2-D matrix (`matrix`) | 96 | about 81 (BF16 and F32, 16 to 34 million elements) |
| Expert bundle, a 3-D tensor analyzed one expert at a time (`experts`) | 16 for the whole bundle + 96 for one expert | about 13 to 14 for the bundle |
| 1-D and other tensors, element statistics only (`elementwise`) | 40 | about 32 |
| LoRA adapter not merged, computed from its factors (`adapter_factors`) | 16 for the base tensor + 64 per element of the factors (rank × (rows + columns)) | about 5 to 8 with a small rank; about 50 to 60 for the factors with a large rank (F32, 4 to 67 million elements) |

For example, a 2-D tensor of 100 million elements is estimated at about 9.6 GB. `--no-memory-guard` turns the guard
off. `--max-tensor-elements N` skips every changed tensor with more than N elements (status `skipped_too_large`,
`results.skipped_too_large`) and is used instead of the guard. When nothing is skipped the report is the same as
without the guard; when something is skipped, what is skipped depends on the memory free at the time. Where the
available memory cannot be read (in practice, outside Linux), the guard does nothing and says so on the screen and in
`<report name>.runinfo.json`. The estimates are for `--method numpy`; with `--method torch` on a GPU the guard still
looks only at main memory.

**Progress file and stopped runs.** Like `assay quant static` (see "Progress file and stopped runs" below),
`assay shape` appends to the `-o` path plus `.partial.jsonl` while it runs. **The counts are written first**: as soon
as the sha256 stage ends, one line holds `diff.counts` and the names of the changed tensors, before any analysis, so
they survive even if the process is later killed outright (for example by the operating system when memory runs out,
exit code 137). After that, one line is appended per analyzed row. When the run is stopped with SIGTERM or Ctrl-C, or
the analysis fails part way, Assay writes the `-o` path plus `.partial.json` (`"status": "incomplete"`,
`"verdict": null`, the counts, and the rows done) and exits with code 4. A partial report is not a result and
`assay report` does not take it (exit code 2). A failure before the counts exist (unreadable input, for example)
leaves no partial report.

## GGUF inspection (coverage of the techniques reported in November 2026)

On 2026-11-26, malicious modifications were reported in GGUF files on Hugging Face that were advertised as "uncensored"
versions (the primary report is Malspark's article https://malspark.com/blog/malicious-gguf-models-hugging-face/ ).
There were two techniques: (a) appending an executable after the last tensor (runtimes read only the tensor ranges, so
the model works normally), and (b) rewriting the chat template so that responses begin with a command, or so that fake
instructions are inserted when a message contains particular words. Below is an honest account of how far Assay's
`files` catches each technique.

| Technique | Caught? | What is reported / conditions |
|---|---|---|
| An executable after the last tensor | **Yes** | warning `gguf_trailing_bytes` if there are trailing bytes. danger `gguf_trailing_executable_or_archive` if they start with an executable, archive or script format, or contain markers of these (PE header, ELF, zip, and so on). Independent of whether there is a base. Zero-only trailing bytes shorter than the alignment unit are notice |
| Bytes hidden in the padding between tensors | **Yes** | warning `gguf_padding_nonzero` for non-zero bytes (danger if there are markers) |
| Rewriting the chat template | **Yes, with a base** | warning when compared with the base GGUF or HF folder (`gguf_chat_template_changed` and so on). Markers in the added parts (commands, fetch locations, fake instructions) are counted by type and add warnings |
| Templates that switch on particular words | **Partly** | Conditions that inspect the message text are counted as `chat_template_marker_content_condition` (notice). With a base, the template change itself is a warning. Without a base, markers are the only clue, and legitimate templates also have conditions on the message text (such as thinking tags), so this stays a notice |
| Rewriting only the second or a later GGUF | **Yes** | Each `.gguf` in a folder is checked one by one, including its structure and template. If templates disagree between GGUF files with the same role (main model, MTP, draft; determined from the GGUF header), warning `gguf_chat_template_inconsistent`. Differences between GGUF files with different roles are notice `gguf_chat_template_differs_across_roles` (sha256 and count per role) |
| Escaping the template engine (the form in public advisories) | **Markers are counted** | References to double-underscore internal attributes inside Jinja tags (`{{ }}`, `{% %}`) (forms such as `.__class__`, `['__globals__']`, `\|attr('__subclasses__')`) are counted as **danger** `chat_template_marker_template_escape` even without a base (with a base, only the increase). The same forms outside tags (plain text, comments) are notice `chat_template_marker_template_escape_text`. Phrasings not in the list of markers are not caught. Templates are not rendered, so whether an escape actually works is not checked |
| Bytes added after the last tensor of a safetensors file or in gaps between tensors | **Yes** | warning `safetensors_trailing_bytes` for trailing bytes (even zeros only). danger `safetensors_trailing_executable_or_archive` if there are markers such as executables at the start or inside. Gaps are warning `safetensors_gap` / `safetensors_gap_nonzero` (danger `safetensors_gap_executable_or_archive` if there are markers). Every safetensors file in the folder is checked (including subfolders, and files with a pickle extension whose contents are safetensors). Independent of whether there is a base |
| A file with a weight extension (.gguf / .safetensors) whose contents are not in that format | **Yes** | danger `weight_extension_format_mismatch`. The contents are scanned the same way as trailing bytes and gaps (first 64MiB and last 1MiB), and the detail records the length of the leading run of zeros, the format from the first non-zero byte, and the types and positions of markers inside. If an executable, archive or script format is found, a separate danger `weight_file_embedded_executable_or_archive`. Independent of whether there is a base |
| No base | **Partly** | `assay files --no-base` runs only the structure checks and the markers in the full template. Even with no findings it does not say "no findings"; exit code 3 (undetermined) |

- **These results were confirmed on synthetic files, not on the actual malicious files that were reported.**
- The official safetensors library (checked with 0.8.0) refuses to load files with trailing bytes (and files with gaps
  or overlaps) (`incomplete metadata, file not fully covered`). Legitimate distributions should not have this form, so
  trailing bytes and gaps are a warning even when they are all zeros. Among the things readers do not refuse, leading
  whitespace in the header is notice, while duplicate keys in the header (readers may interpret them differently) and
  long padding that alignment cannot explain (4,096 bytes or more) are warning. Long padding of whitespace only is
  explained by alignment if the start of the data area is on a power-of-two boundary (up to 1MiB) larger than the
  padding, so it is notice `safetensors_header_alignment_padding`.
- In the public legitimate safetensors files we examined (not including the reported ones), trailing bytes, gaps, overlaps,
  out-of-range data and size mismatches did not appear. Structural findings that can appear in
  legitimate distributions are warning `safetensors_structure_undetermined` for files whose header length cannot be
  read, and notice `safetensors_header_alignment_padding` for long whitespace padding that places the start of the data
  area on a boundary such as 64KiB.
- In the public legitimate GGUF files we examined (not including the reported ones), among those whose structure could be
  determined, trailing bytes and non-zero bytes in gaps did not appear. A structural finding that
  can appear in legitimate distributions is warning `gguf_structure_undetermined` when a custom quantization format makes
  a tensor type unknown.
- If you pass the second or a later part of a split GGUF on its own, only notice `gguf_split_continuation` (saying that
  metadata is compared in the first part) and the structural findings are reported (the metadata was not compared, so
  the exit code is 3 even with no other findings).
- For GGUF files without a tokenizer (`general.type` is mmproj / adapter / imatrix, or there is no
  `tokenizer.ggml.tokens`), the tokenizer and template are not compared with the base, and notice
  `gguf_no_tokenizer_not_compared` is reported. For files that do not correspond to the config of the base language
  model, such as image projectors (clip), config values are not compared either. If nothing was compared with the base,
  the exit code is 3 even with no other findings. The structure checks and the markers in the full template are still
  done.
- For GGUF files exported with MTP (extra layers for next-token prediction) included (qwen35, qwen35moe, qwen4exp,
  glm5-next), block_count is compared with the number of layers in the base + `{arch}.nextn_predict_layers` (only when
  that is at most the number of MTP layers in the base config; recorded in notice `gguf_block_count_includes_mtp`). When a
  draft model (dflash, gemma4-assistant) is compared with the base of the main model, config values are not compared
  (notice `gguf_draft_model_config_not_compared`; the tokenizer and template are compared). The mapping was confirmed
  against the output of llama.cpp's conversion and the values in real public GGUF files; differences in the number of
  layers and so on for other architectures are reported as `gguf_config_differs_from_hf` (warning). Whether
  it matches what was declared is for a person to check.
- When a GGUF-only distribution (it has GGUF files, and no safetensors or pickle-type weights) is compared with a base
  folder in Hugging Face format, and at least one GGUF had its metadata (vocabulary, template, config values) compared
  with the base, auxiliary files and weights that exist only in the base (`file_only_in_base`) and GGUF files that exist
  only in the derivative (`file_only_in_deriv`) are notice (`reason: "gguf_distribution"` in the detail). This is because
  GGUF holds the config, vocabulary and template inside the file, and these are compared as GGUF metadata. GGUF files
  only in the derivative are lowered only when their structure check is complete (no structural warning / danger and no
  `gguf_structure_undetermined`) and their metadata was compared, or they are of a kind that is legitimately not
  compared (the second or a later part of a split, a GGUF without a tokenizer). A GGUF whose structure could not be
  determined stays warning, with `reason: "gguf_structure_undetermined"` in the detail. **When the vocabulary could not be
  compared with the base, neither kind is lowered.** Other files only in the derivative (code,
  executables, archives, pickles, unknown formats, `.gitattributes`, and so on) and actual differences in template,
  vocabulary and config are reported in the usual way. **The weight contents (whether the quantized values are consistent with
  the base) are not compared by this check** (notice `gguf_weights_not_compared_to_base`; with no other findings the exit
  code is 0, and the reason text in the merged report says that the weight contents were not compared). When the chat
  template in the base's tokenizer_config.json or similar files is missing from the derivative folder
  (`chat_template_changed`), this is notice only when that template was actually compared with the template of the
  derivative GGUF (if they differ, `gguf_chat_template_differs_from_hf` is reported as a warning). It stays a warning
  when the derivative folder has a template that differs, when the GGUF has no template, or when they were not compared.
  When the base has templates in two places (`chat_template.jinja` / `chat_template.json` and tokenizer_config.json),
  the one that is not used in priority order is notice (`same_as_effective_base_template: true`) only when the one that
  is used was compared with the GGUF and the two in the base have the same content after normalization. If the two in
  the base differ, it stays a warning.
- The vocabulary of a GGUF is compared with the `tokenizer.json` at the top level of the base folder, and its template
  with the base template at the top level. When there is none at the top level and exactly one in the subfolders (for the
  template, the one next to the `tokenizer.json` that was used comes first), that one is compared, and notice
  `gguf_base_tokenizer_in_subfolder` gives the paths used. When there is no `tokenizer.json`, there are two or more to
  choose from, or it cannot be read, the vocabulary is not compared: warning `gguf_tokens_not_compared_to_base`, a row
  under "not inspected or only partly inspected", and `metadata_compared` false for that GGUF. When the base has templates
  in two or more subfolders to choose from, the template is not compared: warning
  `gguf_chat_template_not_compared_to_base`. `comparison.not_compared` lists what was not compared.
- When a base is compared with a quantized release in safetensors form (MLX and similar), three differences that a
  normal conversion produces are lowered only under these conditions. (1) A chat template present in only one location
  (`chat_template_changed`) is notice (`reason: "effective_template_unchanged"`) when the templates actually used (in
  the same priority order as transformers: `chat_template.jinja` > `chat_template.json` > tokenizer_config.json) exist
  in both and are identical after normalization, and the template present on one side only equals the one used on
  that side. If the templates in use differ, one side has none, the two in the base differ, or the raw bytes of the
  templates in use differ outside tags (line endings or spaces that can change the rendered text), it stays a warning.
  Templates are compared as text and never rendered. (2) Keys under the top-level `quantization` key of config.json
  (how MLX writes its quantization settings) are treated like `quantization_config`: one notice
  `config_quantization_changed` per file, not `config_unlisted_key_changed`. (3) `vocab.json`, `merges.txt` and
  `special_tokens_map.json` missing from the derivative (`file_only_in_base`) are notice
  (`reason: "redundant_with_tokenizer_json"`) only when `tokenizer.json` in the same folder exists on both sides and was
  compared; for `special_tokens_map.json`, tokenizer_config.json must also have been compared and carry the same special
  tokens in the derivative. Vocabulary differences are reported as `tokenizer_changed`. Missing preprocessor
  configs (`preprocessor_config.json` and so on) and files that exist only in the derivative are reported in the usual way.
- Differences in `.gitattributes` / `.gitignore`, and their presence on only one side (`file_differs`,
  `file_only_in_base`, `file_only_in_deriv`), are info. Other findings for the same path (such as
  `bundled_executable_or_archive` if the contents are in an executable format) are still reported.
- End-of-sequence tokens are not a warning if they match any of the base's config.json, generation_config.json or
  tokenizer_config.json. If these disagree within the base, notice `base_eos_token_sources_differ`.
- Phrasings not in the list of marker words are not caught. Markers are clues for raising the priority of what a person
  reads, not thresholds for pass or fail. Zero markers does not mean the template is safe.
- Without a base, no difference can be computed. Inspection without a base does not replace inspection with a
  comparison.
- Trailing bytes are classified by the byte sequences of markers at the start and inside; their contents are not
  analyzed (no disassembly, no unpacking).
- Each gap between tensors is scanned only in its first 64MiB and last 1MiB (the middle of a larger gap is not read; if
  part was skipped, the structure record and the finding keep `scan_truncated: true` and the number of bytes scanned).
  Trailing bytes are read in full.
- GGUF files with 5- to 8-dimensional tensors (for ComfyUI and similar) are also read, with notice
  `gguf_tensor_many_dims`. A file whose leading magic is GGUF is not treated as a format mismatch (danger
  `weight_extension_format_mismatch`). In a folder, files whose first 4 bytes are `GGUF` are treated as GGUF even if
  their extension is not `.gguf`.
- Bundled Python (`*.py`) is neither run nor imported; Assay only reads the syntax tree and counts imports of dangerous
  modules, calls for dynamic execution, process launch, network access and native calls, such constructs at module top
  level (the part that runs on import), and URL / IP address strings (warning `code_file_risky_construct`; top-level
  dynamic execution, process launch or network access is warning `code_file_toplevel_execution`. Only the kinds and
  counts are written, not the text. Files identical to the base are notice). The imports counted are only those of
  modules for network access, process launch, native calls, and dynamic execution and loading; imports of os, sys,
  pathlib and the like go into a field for reference (calls such as os.system are counted). URL / IP strings alone are
  notice `code_file_url_literal`. Code directly inside a class body (which runs on import) counts as top level; code
  inside functions and methods does not. This also appears in legitimate code for custom architectures, so it is not
  danger. If there is `auto_map` but almost no weights, notice `remote_code_without_weights`. Scripts other than `.py`
  remain `bundled_executable_or_archive`.
- For files whose extension and contents differ, the content format is identified from the first bytes, and the detail
  records `detected_format` and `declared_extension`. If a file with a pickle-type extension has contents in another
  format (possibly ONNX, HDF5, TFLite, archives, executables, and so on), warning `pickle_extension_other_format`; if the
  format cannot be identified, warning `pickle_extension_unknown_format`. If the contents are safetensors / GGUF,
  their structure is also checked. ONNX graphs and Keras contents are not inspected (only identified and reported).
- `.bin` files of OpenVINO IR (where the `.xml` with the same name starts as IR) and CoreML (under `.mlmodelc/` or
  `.mlpackage/`) are notice `known_nonpickle_weight_format`. If they start as pickle, zip, an executable or an archive,
  they go to the usual checks. Their contents are not inspected, so they are listed under "not inspected".
- Bundled executables, scripts and archives (by extension or first bytes) are warning `bundled_executable_or_archive`
  (even without a base). torch zip-format weights, .npz, and the safetensors / GGUF files themselves are excluded (the
  pickle and structure checks cover them).
- In the pickle scan, danger is given to global names in the dangerous categories (those directly tied to code
  execution, compilation, process launch, file writing or communication: os, subprocess, builtins.eval,
  torch._inductor.codecache and so on) and to nested loading. Other unknown global names are warning
  `pickle_unknown_global`. Entries in a zip that the standard library cannot read (special flags in the zip
  specification such as encryption, mismatched names in the headers, and so on) and zips that cannot be opened are read
  again in memory from the local file headers and scanned (stored and deflate only; nothing is written; the decompressed
  size is limited to `--max-pickle-bytes` per entry, and the total of these re-reads is limited to the same value).
  Dangerous global names found this way are danger `pickle_dangerous_global` (`raw_zip_members` in the detail), and the
  warning `zip_member_unreadable` for the fact that the entries could not be read stays (with the result of the re-read,
  `raw_scan`, for each entry). Files with a pickle-type extension and no pickle marker at the start (a protocol 0 pickle
  looks like text at the start) are also read as pickle opcodes, and they are danger only when global names in the
  dangerous categories (that are valid Python names) are extracted and paired with call opcodes (REDUCE, INST, OBJ,
  NEWOBJ, NEWOBJ_EX) (`head_kind` and `called_globals` in the detail; if reading fails partway, the decision is made from
  what was read up to that point). Otherwise, warning `pickle_extension_unknown_format`. Archives other than zip, such
  as 7z, rar, tar and gzip, are not opened and are listed under "not inspected" (`format_not_inspected`).
- Templates are not rendered, so anything that only shows up when a template is rendered is not checked.

**How this differs from gguf-radar**: gguf-radar (MIT, https://github.com/Root0ne/gguf-radar ), published by the author
of the Malspark report, is a tool that scans a single file on its own to find dangerous templates and trailing bytes, and
can also rebuild a cleaned GGUF without changing the weights. Assay is an acceptance inspection tool that compares against
the base and looks at differences in templates and metadata and, for safetensors, in the weights. Their purposes differ,
so we recommend using both.

## `assay quant static`

`assay quant static FULL QUANT -o r.json [--decl decl.json]` compares a quantized version (QUANT) with the
full-precision version it was made from (FULL), tensor by tensor. **It does not run the model.** It reads one tensor at
a time and computes on the CPU with numpy (torch is used only with `--spectral-device`). FULL and QUANT are folders of
safetensors or `.gguf` files (reading `.gguf` needs the `gguf` extra). Tensors are matched by name. Between a safetensors
folder and a GGUF file, names are translated with the tensor name map of gguf-py. For attn_q / attn_k, whether the
reordering of rotary pairs that llama.cpp applies when converting is present is chosen from the data, by the same
rule for quantized tensors, tensors compared on the F16 grid and unquantized tensors: the side closer to the stored
values (smaller squared error) is taken (the candidate is recorded per row as `transform`, the choice as
`transform_choice`, with the fields `op`, `candidates`, `chosen`, `expected` and `sq_error`). Weights that neither side
explains still show their unexplained elements. Assay does not check which arrangement the architecture needs. The
choice is made per tensor; `transform_choice.expected` only records the converter's default for the architecture name,
and the choices are totalled in `summary.transform_choice` (`n_permuted`, `n_not_permuted`, `n_differs_from_expected`
with the first 50 names in `differs_from_expected`, and `mixed` when the choice differs between tensors of one file).
Only rows where a choice was recorded are counted (`n_tensors`); tensors that were not compared (shape mismatch, values
that are not finite on the full-precision side) are not, and a row whose squared error is not finite for either
arrangement could not be chosen from the data: its `transform_choice` has the field `undetermined`, its `chosen` is only
the arrangement used for the comparison, and it is counted only in `n_undetermined`; `rule` has the details. When a
choice differs from `expected`, or the choices are mixed, one line says so in `verdict_notes` and on the screen; the
verdict and the exit code do not change. A file whose attn_q / attn_k are stored in the other arrangement matches the full-precision weights
here but can compute differently; that is for `assay quant cross` to show, not for this check. When the quantized side is a GGUF file and a tensor's stored shape has extra dimensions of length 1 compared with the full-precision shape (some files write every tensor with four dimensions, so a `[4096, 4096]` weight is stored as `[1, 1, 4096, 4096]`), the tensor is compared in the full-precision shape: dimensions of length 1 do not change the order of the elements, and GGUF blocks follow that order. The stored shape is kept in the row as `length1_dims_ignored.quant_shape`, the tensors are counted in `summary.length1_dims_ignored`, and one line in `notes` says so. Any other difference in shape is still a shape mismatch (`kind: "shape_mismatch"`, not compared): extra dimensions of length 1 on the full-precision side instead, the same elements in another arrangement such as (2, 3) and (3, 2), and for a block-quantized type a different innermost dimension. When both sides store a tensor with the same extra dimensions of length 1, the shapes are equal and the tensor is compared as before, in the stored shape; its spectral ratio is then computed on a single row and is much less sensitive. Give a full-precision side in the ordinary shape. The GGUF IQ types are described in "GGUF IQ types" and EXL3 separately in "EXL3 in `assay quant static`" below.

**Architectures with their own conversion rules.** For some architectures the GGUF converter of llama.cpp does more than rename tensors. Assay carries those rules for them (in this version only `muse-glimmer`), so a safetensors folder can be compared with such a GGUF even when the installed `gguf` package does not know the architecture name. For `muse-glimmer` (the text model): `language_model.` is removed from the full-precision names before they are looked up, as the converter does. The vision tensors (`model.vision_tower.`, `model.vision_adapter.`, `model.vision_projection.`), which the converter writes to a separate mmproj file, are not matched, not counted as unmatched and not compared (`mapping.arch_rules.mmproj_excluded`). attn_q / attn_k are expected in the reordered arrangement (`transform_choice.expected` is `permuted`), with the head counts of the GGUF, which must agree with `config.json` when it has them. The converter always reorders them, so a file whose rows are in the other order is not accepted, unlike the other architectures above: the row's `transform_choice` and `summary.transform_choice` get `against_rule`, the screen and `verdict_notes` say so, and with a declaration the rule `converter_row_order` fails whatever is declared (the rule is listed only then). The four norms per layer whose names end in `layernorm.weight` are compared after adding 1.0 as the converter does (in float32, or in float16 for an F16 tensor); the final norm is not shifted. This shift is applied by the rule, not chosen from the data, so a file whose norms lack it is reported as different; such rows carry `transform` with `op` `norm_shift`, and `summary.norm_shift` counts them. The converter also writes, for each layer, `attn_q_norm` (every element `qk_scale_factor` of `config.json`, taken from `text_config` when present) and `attn_k_norm` (every element 1.0), which have no full-precision counterpart. They are compared with those values under the names `synthesized:<GGUF name>` (the row's `mapping` says where the value came from, and `summary.synthesized` counts them); a difference counts like any other difference of an unquantized tensor, and one missing from the file counts as an unmatched full-precision name. When the value cannot be read from `config.json`, only that every element of `attn_q_norm` is equal is checked and the row is unsupported, which is not a pass: it fails the default rule `allow_unsupported = false`, and with `allow_unsupported = true` it stays uncovered (not judged) with one line in `verdict_notes`. The same holds when one of the two tensors is stored in a type whose values Assay cannot read. The length of both tensors is `head_dim` of `config.json`; when that cannot be read, it is taken from `<arch>.attention.key_length` of the GGUF itself, so the length of `attn_k_norm` is then not checked against the full-precision side, only its values. With several full-precision sources (`--full-alt`), give each one its `config.json`: on a source without a readable value `attn_q_norm` is not compared, so those tensors are not compared between the sources and fail the default rule `allow_inconsistent_sources = false`. Names that do not fit the rule (head counts that disagree with `config.json`, rows that do not fit the reordering, a length that disagrees with the GGUF) are not matched and are listed with the reason in `mapping.arch_rules.not_mapped`. When the installed `gguf` knows the architecture, its tensor name map is used as well and only the names on which both tables agree are matched (`mapping.map_source`, `mapping.arch_rules.name_table_check`), so the result is the same either way. Comparisons of GGUF with GGUF, and other architectures, are unchanged.

### What is measured

- **Deviation in steps under the stored scales.** For each element, |x − y| divided by the step of its block, where x
  is the full-precision value and y the dequantized value. With nearest rounding it is at most half a step. The
  comparison is exact (`2*|x - y| > |step|`, no tolerance). Elements over half a step (`n_over_half`) are broken down
  into those at the end of the code range (`n_over_half_at_range_limit`) and those within the rounding error of the
  stored scale; the remaining ones are **unexplained** (`n_over_half_unexplained`). Stored codes that differ from the
  nearest codes are counted the same way (`n_code_mismatch`, `n_code_mismatch_unexplained`). The rules are written in
  the report (`params.over_half_rule`, `params.beyond_scale_rounding`, `params.unexplained`)