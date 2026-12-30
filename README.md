# RymoMat — rýmové packy

Datové balíčky (packy) pro aplikaci [RymoMat](https://github.com/lioilsources/RymoMat):
fonetický slovník rýmů a doložené rýmy z korpusů volných děl. Soubory packů jsou v GitHub
Releases (`cs-v1`, `en-v1`, …), `catalog.json` je seznam dostupných packů s URL a sha256.

Packy generuje pipeline v repu RymoMat (`run/rymo release <lang>`); formát popisuje
`docs/PACK_FORMAT.md` tamtéž.

## Licence

Packy se šíří pod licencí **CC BY-SA 4.0**. Atribuce je v každém zipu (`ATTRIBUTION.md`)
a v souborech `ATTRIBUTION-<jazyk>.md`.

- `cs`: Korpus českého verše (Ústav pro českou literaturu AV ČR), FrequencyWords
- `en`: PoeTree (texty z Project Gutenberg), FrequencyWords, CMU Pronouncing Dictionary (BSD 2-Clause)
- `de`: PoeTree, FrequencyWords, german-ipa-dict (Wiktionary)
- `es`: PoeTree (jen část DISCO), FrequencyWords
- `pt`: PoeTree, FrequencyWords
