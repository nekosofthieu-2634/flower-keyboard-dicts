# Flower Keyboard Dictionary Packs

Ready-to-host gzipped dictionary packs (`dict_<code>.txt.gz`) for **Flower Language Keyboard**.

- **Total packs:** 58 languages (1503.2 KB total compressed)
- **Format:** UTF-8 FrequencyWords (`<word> <frequency>` or 3-column phonetic/pinyin/kana mapping), GZIP compressed.
- **License / Attribution:** Word frequency lists derived from [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords) (MIT License / OpenSubtitles).

## Quick Publish to GitHub + jsDelivr CDN (Free)

1. Create a public GitHub repository (e.g. `flower-keyboard-dicts`).
2. Push this folder's contents to the repository:
   ```bash
   cd dist/dictionary_packs
   git init
   git add .
   git commit -m "Add initial dictionary packs v1"
   git branch -M main
   git tag v1
   git remote add origin https://github.com/nekosofthieu-2634/flower-keyboard-dicts.git
   git push -u origin main --tags
   ```
3. Paste the jsDelivr CDN URL into `DictionaryPackDownloader.DICTIONARY_CDN_BASE_URL`:
   ```kotlin
   const val DICTIONARY_CDN_BASE_URL: String =
       "https://cdn.jsdelivr.net/gh/nekosofthieu-2634/flower-keyboard-dicts@v1/dictionaries"
   ```
