# LinguaScroll

Learn a language by scrolling. Each card is a short text with the pronunciation above every word and the meaning below it.

Languages to learn: Traditional Chinese (with Cantonese, Taiwanese and Philippine Hokkien readings), Cantonese, Spanish, French, German, Italian, Portuguese, Russian, Japanese, Korean, Tagalog, Hindi and English.

You can learn from English, Spanish, Traditional or Simplified Chinese, Hindi, French, Portuguese, Russian, German, Japanese, Korean, Italian or Tagalog. The app's buttons, word meanings, translations and grammar lessons all switch to that language, and it is left out of the languages offered.

## Run it

It is one HTML page plus JSON files, with no build step. The page loads its data over HTTP, so opening `index.html` directly will not work. From this folder:

    python3 -m http.server 8000

Then open http://localhost:8000.

Listening uses the voices on your device. Saved words and progress stay in your browser. Settings (Aa) can save them as a backup file or code and load them on another device. In Chrome and Edge it can also keep one file up to date by itself. Claude's writing feedback only appears when the app runs on claude.ai.

## Sources

- Everyday sentences: [Tatoeba](https://tatoeba.org), CC BY 2.0 FR
- Stories: [African Storybook](https://github.com/global-asp/global-asp), CC BY
- Academic passages: [FLORES-200](https://github.com/facebookresearch/flores), CC BY-SA 4.0
- Chinese study sentences: [hsk-sentences-audio](https://github.com/no7z/hsk-sentences-audio), CC BY-SA 4.0
- Word meanings: [Wiktionary](https://en.wiktionary.org), CC BY-SA; [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict), CC BY-SA 4.0; [kengdic](https://github.com/garfieldnate/kengdic), MPL 2.0; [Korean Basic Dictionary](https://krdict.korean.go.kr), National Institute of Korean Language, CC BY-SA 2.0 KR
- Base forms and pronunciation: [Langle](https://github.com/stkhat/langle), CC BY-SA 4.0; [ipa-dict](https://github.com/open-dict-data/ipa-dict), MIT
- Taiwanese (Hokkien) readings and all recordings in `audio/tai`: [臺灣台語常用詞辭典](https://sutian.moe.edu.tw/) (Dictionary of Frequently-Used Taiwanese Taigi), Ministry of Education, Taiwan, [CC BY-ND 3.0 TW](https://creativecommons.org/licenses/by-nd/3.0/tw/). Recordings are the original MP3 files, unaltered, stored back to back in bundles; the app trims, paces and joins them on the device as they play; they are not covered by any other license in this project. Copied from the [KipSutianDataMirror](https://github.com/ChhoeTaigi/KipSutianDataMirror)
- Philippine Hokkien (early version): readings worked out from the same dictionary and the sound rules, Manila word lists and entries of [Wiktionary](https://en.wiktionary.org/wiki/Category:Philippine_Hokkien), CC BY-SA 4.0. It plays the same Taiwanese recordings, syllable by syllable, picked to match Philippine tones
- Smoother Hokkien voice (optional download): [Guā-hâng TTS](https://huggingface.co/Ryanjelly/gua-hang-taigi-tts) by Ryan Jelinek, CC BY-SA 4.0, browser version by [wcAmon](https://github.com/wcAmon/taigi-tts-web). Computer-made speech; see `voice/NOTICE.txt`
- Cantonese readings, and Taiwanese ones the dictionary lacks: [ToJyutping](https://github.com/CanCLID/ToJyutping), [Taibun](https://github.com/andreihar/taibun)
- Meanings in languages other than English: [Langle](https://github.com/stkhat/langle) dictionaries, built from Wiktionary, Wikidata and EJDict, CC BY-SA 4.0
- Sentences in languages other than English: human translations from Tatoeba, FLORES-200 and African Storybook where they exist; the rest were made by a program with [Mozilla's Firefox translation models](https://github.com/mozilla/translations), MPL 2.0

The meanings were shortened, matched to each text automatically and partly corrected by hand. The annotated data in `data/` is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
