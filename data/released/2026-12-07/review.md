---
verdict: red
one_line: Three factual errors to fix, plus duplicate Ergo and Qwen4 coverage.
issue_date: 2026-12-07
issue_shape: amber
issue_sha256: 080b5fee9ecca57aecaae1029032d9b60d5af372470b10d6bf798eae83bac95f
generated_at: "2026-12-06T21:21:50.173868+00:00"
prompt_version: v1.3.0
findings_total: 6
findings_by_severity: blocking=0 major=3 minor=3 note=0
findings_echoes: 0
findings_dropped: 0
thresholds_version: v1.0-2026-08-02
llm_model: claude-sonnet-5-5
---

# Editor's Review -- 2026-12-07

**Verdict**: RED (3 major, 3 minor). Three factual errors to fix, plus duplicate Ergo and Qwen4 coverage.

The verdict is computed by code from the finding severities below, under threshold table `v1.0-2026-08-02`. verdict rule: major >= 3 (Three substantive editorial defects is not three fixes, it is a draft that did not come out right. Re-summarise beats patching.)

## Hands-On

**[MAJOR] f001 -- factual_grounding** (text_edit)
- Target: "Alibaba's Qwen releases an open multimodal model that runs only 3.8 billion parameters per word" -> summary
- Quote: "Qwen4-35B-A3B is a mixture-of-experts model (35B total, ~3.8B active per token)"
- Fix: Correct the parameter count: the source gives about 35B main parameters plus about 20.5B PLE embedding parameters (about 56B total), with about 3.8B active per token. Remove the bare '35B total' claim.

**[MAJOR] f002 -- factual_grounding** (text_edit)
- Target: Hands-On intro -> synthesis
- Quote: "The one measured gain, Hugging Face's 39% to 55%, comes from its own test."
- Fix: Remove the claim that this is the one measured gain. The Qwen4 source also reports a jump from 39.2% to 64.7% on SWE-bench Pro tasks. Reword to say the 39% to 55% figure is Hugging Face's own measurement.

**[minor] f006 -- drift** (structural)
- Target: "Alibaba's Qwen releases an open multimodal model that runs only 3.8 billion parameters per word" -> headline
- Quote: "Alibaba's Qwen releases an open multimodal model that runs only 3.8 billion parameters per word"
- Fix: This and the Vercel Qwen4-35B-A3B story cover the same model. Merge them into one story, or differentiate them clearly.


## Currents

**[MAJOR] f003 -- factual_grounding** (text_edit)
- Target: "Mistral's AI text watermark leaves output quality untouched and still works with fast serving" -> summary
- Quote: "Its TextOrca detector catches 91-95% of watermarked 256-token responses"
- Fix: Attribute the 91-95% detection rate to Keyrings and Keyrings + Copula, as the source does, not to the TextOrca detector alone.

**[minor] f004 -- trust_flags** (text_edit)
- Target: "Mistral's AI text watermark leaves output quality untouched and still works with fast serving" -> summary
- Quote: "Keyrings is a published method with measured detection on 256-token responses and Lean-checked guarantees."
- Fix: Delete this sentence. It restates the preceding sentence and works as a default-restating flag.

**[minor] f005 -- drift** (carry_forward)
- Target: "Amazon releases its first open-weights model, a trillion-parameter coder priced at $1 per million tokens" -> summary
- Quote: "Amazon's Ergo, its first open-weights model, has 1.1 trillion parameters"
- Fix: This duplicates the Pulse story on Ergo. Merge it, or reference the Pulse and add only the new pricing detail.


## Recommendations before release

- [MAJOR] (f001, text_edit) Correct the parameter count: the source gives about 35B main parameters plus about 20.5B PLE embedding parameters (about 56B total), with about 3.8B active per token. Remove the bare '35B total' claim.
- [MAJOR] (f002, text_edit) Remove the claim that this is the one measured gain. The Qwen4 source also reports a jump from 39.2% to 64.7% on SWE-bench Pro tasks. Reword to say the 39% to 55% figure is Hugging Face's own measurement.
- [MAJOR] (f003, text_edit) Attribute the 91-95% detection rate to Keyrings and Keyrings + Copula, as the source does, not to the TextOrca detector alone.
- [minor] (f004, text_edit) Delete this sentence. It restates the preceding sentence and works as a default-restating flag.
- [minor] (f005, carry_forward) This duplicates the Pulse story on Ergo. Merge it, or reference the Pulse and add only the new pricing detail.
- [minor] (f006, structural) This and the Vercel Qwen4-35B-A3B story cover the same model. Merge them into one story, or differentiate them clearly.

## Ratification call

**Computed verdict**: RED
**Arman's call**: ___
