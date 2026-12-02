# script-forge

**Script Forge** (skill name `script-forge`) — a standalone script-forming
skill for faceless, AI-voiced YouTube channels in Indonesian and English. It turns
a topic into a locked production script: three up-front decisions (kind, telling
mode, register), a researched fact sheet (or a story bible for fiction), a beat
map, a one-idea-per-line production table, and a clean TTS script.

The skill is written in Bahasa Indonesia (with English-specific rules where
needed) and has no dependency on any other skill.

## Three independent axes (decided before writing)

| Axis | Values |
|---|---|
| JENIS (kind) | FAKTA · FIKSI-MURNI · FIKSI-BERBASIS-NYATA (inspired by; names/places changed; mandatory disclaimer) |
| MODE TUTUR (for FAKTA) | DOKUMENTER (explanatory, in-line attribution, thematic chapters) vs DRAMATIS (cold open, present-tense scenes, cliffhangers, marked dramatization) — structurally different, with a measurable contrast checklist |
| REGISTER | formal · semi-santai · santai (EN: formal · conversational · casual) |

## Contents

- `SKILL.md` — the skill (≈300 lines): axes, research gate, length-vs-facts rule, unified hook doctrine, structure, line writing, gates, ethics summary, output format, interfaces, prohibitions.
- `references/mode-tutur.md` — DOKUMENTER vs DRAMATIS contrast table, recipes, tags, metrics K1–K8 with bands/thresholds.
- `references/profil-register.md` — register profiles (ID + EN), lint word lists, measured-vs-[T] status, appendix on "begundalan".
- `references/lembar-fakta.md` — research protocol, source hierarchy, "independent", conflict handling, fact-sheet template.
- `references/fiksi.md` — story-bible template, FIKSI-MURNI, FIKSI-BERBASIS-NYATA rules and disclaimers.
- `references/etika-kebijakan.md` — real tragedies, living survivors, AI disclosure, inauthentic content, labels (policy summary dated 2026-11-30).
- `references/dialog-subtitle-kartu.md` — dialogue moment table, dominant/leaking emotion, subtitle speaker tags, text cards (moved from v1).
- `references/rancangan-router-kasus.md` — case-router design document (proposal; not live).
- `scripts/naskah_cek.py` — stdlib-only `lint` (word-boundary, ID/EN), `ukur` (words, sentences, tags, duration) and `kontras` (A-vs-B mode contrast incl. 5-gram overlap).

## Output contract (for clipper-ultimate and other consumers)

A script file `naskah-<slug>.md` contains a table with the exact columns
`ID | Bab | Narasi / Dialog | Catatan sutradara | Niat visual | Sumber | Kata | Est. dtk`
and a section titled `## Naskah bersih untuk TTS` (one line per ID, `S01 | text`,
no stage directions; pronunciation list is a separate section). One line = 1–2
sentences, ≤ ~25 words. Machine tags live at the start of the `Catatan sutradara` cell.

## Version history

- **2.2.1** (2026-12-02) — canonical rename: the skill's folder and frontmatter name are now `script-forge` (previously the live folder was `pembentuk-naskah` while the repo used `script-forge`); the old name "Pembentuk Naskah" remains only in dated historical entries below. No rule changes.
- **2.2.0** (2026-12-02) — cross-skill joints: canonical cross-skill standard (`references/standar-lintas-skill.md` — loudness map, the two meanings of "42 characters", the shared script-lock gate map, a glossary of colliding terms); analyzer reports (video-analyzer playbooks, script-analyzer findings, audio-analyzer recipes) gain an intake point as writing material subordinate to the fact sheet (§9), recorded via a new `Referensi analisis:` header field (§1.4); a complete worked example script ships in `examples/` and is verified readable by the clipper converter.
- **2.1.1** (2026-12-02) — release hygiene: `VERSION` file and this history aligned with the skill version (both were left at 2.0.0 in the 2.1.0 release). No rule changes.
- **2.1.0** (2026-12-02) — clip-on style consumption (§1.5): an attached clip-on from the Video Creator Clip-On Style series supplies structure and numeric targets under a strict conflict hierarchy (fact rules → user gate → the three axes → clip-on); evidence classes (TERUKUR/CAMPURAN/KESAN) govern what may become a writing target; `Clip-On:` header field; §7.1 gate check and §11 prohibition #13 added.
- **2.0.0** (2026-12-01) — three axes (JENIS / MODE TUTUR / REGISTER); DOKUMENTER vs DRAMATIS made structurally different with a measurable contrast check; research protocol and fact-sheet/story-bible templates; length-vs-facts rule and format budgets (Shorts, segment, mid-form, long); ethics and policy section; unified hook doctrine (aligned with clipper-ultimate K2/K9 scope); mandatory clean TTS section and line granularity; English support (register, lint, tempo [T]); lint false positives fixed (word boundaries, header excluded); "Tiga prinsip" now correctly lists four; no dependency on stickman-by-richy; scripts/naskah_cek.py added; SKILL.md detail moved to references/.
- **1.0.0** (2026-12-01) — initial release: Pembentuk Naskah skill (post completeness-audit revision) + the case-router design document.

## License

Proprietary — all rights reserved. See `LICENSE`.
