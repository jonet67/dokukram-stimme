# Vorlesestimme „Anna“ für Dokukram

Sprachausgabe auf Deutsch, Englisch, Spanisch, Italienisch und Portugiesisch, die vollständig auf iPhone, iPad und Mac läuft. Die App [Dokukram](https://dokukram.app) lädt jede Sprache auf Wunsch als eine Datei (je 238 MB) aus den [Releases](../../releases).

| Sprache | Datei | SHA-256 |
|---|---|---|
| Deutsch | `anna-1.dkstimme` (v1) | `98f34f81fc920683c17a6f2a0f12ca21934497e486b23cd540ffb1bd92439b23` |
| Englisch | `anna-en-1.dkstimme` (v2) | `ae0aa782d88beed82cdb6c1fb151c930e05ead3ec5d2f90863b0041d4d03c705` |
| Spanisch | `anna-es-1.dkstimme` (v2) | `7bb10f2f38b28894dcda720a5349e44630f1597c4ab90c7f0e6d52b387015ec9` |
| Italienisch | `anna-it-1.dkstimme` (v2) | `189b243dd09cdf5a1a0f5bb544154e8a5ef0aa69c148ad2eb54062ee49c1b660` |
| Portugiesisch | `anna-pt-1.dkstimme` (v2) | `a6116d62c98cefadf12d87f0858e4e2b860879c479c53579e93c1c257c29e2ad` |

## Herkunft und Lizenz

Lizenz: [Creative Commons Namensnennung 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

- **Sprachmodelle:** [Pocket TTS](https://huggingface.co/kyutai/pocket-tts), Fassungen der fünf Sprachen, von Kyutai (CC BY 4.0)
- **Core-ML-Bauplan:** [pocket-tts-coreml](https://huggingface.co/FluidInference/pocket-tts-coreml) von Fluid Inference (CC BY 4.0)
- **Stimme:** Sprecherin aus dem [CSTR VCTK Corpus](https://datashare.ed.ac.uk/handle/10283/3443) von C. Veaux, J. Yamagishi und K. MacDonald, The Centre for Speech Technology Research (CSTR), University of Edinburgh (CC BY 4.0)

**Änderungen:** Für Deutsch, Spanisch, Italienisch und Portugiesisch wurden die Gewichte vom Herbst 2026 in den Core-ML-Bauplan übernommen (halbe Genauigkeit); Englisch ist die Core-ML-Fassung von Fluid Inference. Nur die Stimme „Anna“ ist enthalten, alles ist je Sprache in eine Datei gepackt.

Die Genannten haben mit Dokukram nichts zu tun und empfehlen es nicht.

## English

Text-to-speech voices (German, English, Spanish, Italian, Portuguese) for the Dokukram app, running fully on device. Based on Pocket TTS by Kyutai, the Core ML layout by Fluid Inference and a VCTK speaker, all CC BY 4.0. Changes: except for English, the autumn 2026 weights were moved into the Core ML layout at half precision; one voice only, packed into a single file per language.
