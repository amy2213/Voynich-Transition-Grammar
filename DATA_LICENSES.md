# Third-Party Data Rights and Attribution

The repository `LICENSE` applies to original project software and documentation.
It does not relicense third-party corpora, transcriptions, or source texts.
Those materials remain subject to their own source terms.

This file records the best source-specific rights information verified for the
frozen datasets. It is a provenance record, not legal advice.

| Dataset group | Recorded status | Source and attribution requirement |
|---|---|---|
| Voynich transliterations from voynich.nu, including Zandbergen-Landini and the LSI interlinear file | CC0-1.0 | The voynich.nu legal page states that its collected manuscript transliterations are available under CC0. René Zandbergen requests source acknowledgment. Cite the individual transliterators identified in `data/manifests/source_notes.md`. |
| AncientLanguages/Voynich Hugging Face snapshot | Underlying transcription rows: CC0-1.0 | The project uses the Zandbergen-Landini transcription rows derived from voynich.nu. The Hugging Face dataset card requests attribution to the original contributors. |
| Project Gutenberg 22120 and 10900 | Not restricted by United States copyright | Project Gutenberg states that its eligible text is unrestricted under United States copyright law. Its license and trademark terms still apply when Project Gutenberg identifiers or boilerplate are retained. Users outside the United States must check local law. |
| Leipzig Wikipedia corpora | CC-BY, as recorded by the downloaded corpus sources | Attribute the Leipzig Corpora Collection and the source publication identified in `data/manifests/source_notes.md`. The repository does not grant additional rights. |
| Universal Dependencies Ottoman Turkish DUDU | CC-BY-SA-4.0 | Attribute Enes Yılandiloğlu and the Universal Dependencies project. Share adaptations under the same license when required. |

Primary references:

- voynich.nu legal and licensing statement: https://voynich.nu/roadmap.html#legal
- AncientLanguages/Voynich dataset card: https://huggingface.co/datasets/AncientLanguages/Voynich
- Project Gutenberg license: https://www.gutenberg.org/policy/license
- Universal Dependencies Ottoman Turkish DUDU repository: https://github.com/UniversalDependencies/UD_Ottoman_Turkish-DUDU
- Leipzig Corpora Collection: https://wortschatz.uni-leipzig.de/en/download

When adding a dataset, record its source URL, exact license or rights status,
required attribution, local path, and checksum before using it in a reported
analysis. Do not infer that a source is covered by the repository MIT license.
