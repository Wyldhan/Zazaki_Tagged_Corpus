# Vate Zazaki Tagged Corpus

> **Important:** This tagged corpus has **not** yet undergone expert linguistic validation.

This repository contains the corpus file:

- `Vate_Zza_ Tagged_ Corpus.tagged`

The corpus was built by combining and adapting resources from:

- [Wyldhan/Zazaki_Corpus](https://github.com/Wyldhan/Zazaki_Corpus)
- [Wyldhan/Kurdish-Pos-Tagger](https://github.com/Wyldhan/Kurdish-Pos-Tagger)
- [sinaahmadi/KurdishHunspell](https://github.com/sinaahmadi/KurdishHunspell)

## About

This is currently the largest tagged Zazaki corpus prepared by the author.

The corpus is **not yet fully validated/reviewed**. Researchers should treat it as a high-value working resource and apply their own quality checks for critical tasks.
It is shared for research use, but it should be treated as a pre-validated resource until expert review is completed.

## Corpus Content (Local Inspection)

The `.tagged` file is a plain-text corpus with a short metadata header followed by a single long token stream.

- Header lines include:
  - creation date (`2026-03-30 21:50:08`)
  - declared token count (`2,036,696`)
  - dictionary files (`zza-Latn.dic`, `zza-Latn.aff`)
  - token format declaration (`word_POS`)
- File size is approximately **20.27 MB**.
- The body stores tokens as whitespace-separated `word_POS` items (example: `serran_NOUN.FEM`, `kerd_VERB`).
- Local parsing identified **14 distinct POS labels**.
- Local parsing also shows a notable amount of `UNK` items, which is expected for a large automatically tagged resource and should be considered during downstream filtering/evaluation.

Observed high-frequency labels in local parsing:

- `NOUN.MASC`
- `UNK`
- `VERB`
- `ADP`
- `NOUN.FEM`
- `PRON`

## License

This corpus is licensed under **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)**.

- Scientific and academic use is allowed with proper attribution.
- Commercial use is not allowed without prior written permission from the author.

See the `LICENSE` file for details.

## Citation

If you use this corpus in a paper, thesis, or report, please cite this repository and acknowledge the source repositories listed above.

Suggested citation format:

```text
Yildizhan, V. (2026). Vate Zazaki Tagged Corpus [Data set].
GitHub repository.
```

## Contact

- GitHub: [Wyldhan](https://github.com/Wyldhan)
- Email: [vyildizhan@outlook.com](mailto:vyildizhan@outlook.com)

## Notes

- File format: `.tagged`
- Language focus: Zazaki (zza)
