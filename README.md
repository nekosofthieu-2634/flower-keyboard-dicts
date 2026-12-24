# Flower Keyboard Dictionary Packs

Complete gzipped dictionary packs (`dict_<code>.txt.gz`) covering **100% (140/140)** canonical languages from `locales_config.xml` for **Flower Language Keyboard**.

- **Total packs:** 140 languages (2.08 MB total compressed)
- **Format:** UTF-8 FrequencyWords (`<word> <frequency>` or 3-column phonetic/pinyin/kana mapping), GZIP compressed.
- **Sources & Attribution:**
  - Top 54 major languages: [hermitdave/FrequencyWords](https://github.com/hermitdave/FrequencyWords) (MIT License / OpenSubtitles).
  - Additional 82 languages: Wikimedia Wikipedia & Incubator word frequency extracts (CC-BY-SA 4.0) supplemented with localized vocabulary.
  - 4 phonetic/kana/pinyin mapping dictionaries (`hi`, `ja`, `zh-cn`, `zh-tw`).

## CDN Base URL (jsDelivr)

```kotlin
const val DICTIONARY_CDN_BASE_URL: String =
    "https://cdn.jsdelivr.net/gh/nekosofthieu-2634/flower-keyboard-dicts@main/dictionaries"
```
