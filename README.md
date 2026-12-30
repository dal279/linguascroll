# LinguaScroll

Learn a language by scrolling. Each card is a short text with the pronunciation above every word and the meaning below it.

Languages: Traditional Chinese (with Cantonese and Taiwanese readings), Cantonese, Spanish, French, German, Italian, Portuguese, Russian, Japanese, Korean and Tagalog.

## Run it

It is one HTML page plus JSON files, with no build step. The page loads its data over HTTP, so opening `index.html` directly will not work. From this folder:

    python3 -m http.server 8000

Then open http://localhost:8000.

Listening uses the voices on your device. Saved words and progress stay in your browser. Claude's writing feedback only appears when the app runs on claude.ai.

## Sources

- Everyday sentences: [Tatoeba](https://tatoeba.org), CC BY 2.0 FR
- Stories: [African Storybook](https://github.com/global-asp/global-asp), CC BY
- Academic passages: [FLORES-200](https://github.com/facebookresearch/flores), CC BY-SA 4.0
- Chinese study sentences: [hsk-sentences-audio](https://github.com/no7z/hsk-sentences-audio), CC BY-SA 4.0
- Word meanings: [Wiktionary](https://en.wiktionary.org), CC BY-SA; [CC-CEDICT](https://www.mdbg.net/chinese/dictionary?page=cc-cedict), CC BY-SA 4.0; [kengdic](https://github.com/garfieldnate/kengdic), MPL 2.0; [Korean Basic Dictionary](https://krdict.korean.go.kr), National Institute of Korean Language, CC BY-SA 2.0 KR
- Base forms and pronunciation: [Langle](https://github.com/stkhat/langle), CC BY-SA 4.0; [ipa-dict](https://github.com/open-dict-data/ipa-dict), MIT
- Cantonese and Taiwanese readings: [ToJyutping](https://github.com/CanCLID/ToJyutping), [Taibun](https://github.com/andreihar/taibun)

The meanings were shortened, matched to each text automatically and partly corrected by hand. The annotated data in `data/` is shared under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/).
