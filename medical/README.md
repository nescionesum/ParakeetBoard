# Medical vocabulary

`medical-en.txt` is downloaded by ParakeetBoard (Settings > Medical vocabulary) and used as an
extra dictionary so autocorrect accepts medical terms. It is not bundled in the APK.

- Base list: [@cspell/dict-medicalterms](https://www.npmjs.com/package/@cspell/dict-medicalterms)
  4.1.9, itself based on OpenMedSpel (R. Robinson, e-MedTools) and MTH-Med-Spel-Chek
  (Rajasekharan N.), merged by Aristotelis P. (Glutanimate). Licensed GNU GPL v3 or later
  (see `LICENSE`). Filtered to entries of letters, hyphens and apostrophes, 3 to 40 characters.
- Supplement (lines with a frequency of 120): newer drug names and emergency/cardiology
  abbreviations added for ParakeetBoard.

Format: one word per line, optionally followed by a TAB and a frequency (1 to 255).
Lines starting with `#` are comments.
