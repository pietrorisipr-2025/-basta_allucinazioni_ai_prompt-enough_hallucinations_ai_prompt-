---
license: cc-by-4.0
language:
- it
- en
- fr
- de
- es
- pt
- ar
- hi
- zh
tags:
- ai
- prompt
- hallucination
- custom-instructions
- truthfulness
- multilingual
task_categories:
- text-generation
pretty_name: Basta allucinazioni AI prompt
size_categories:
- n<1K
---

# Basta allucinazioni / Enough hallucinations

A small multilingual prompt dataset for AI custom instructions. The goal is to encourage an AI system to admit uncertainty instead of inventing an answer.

## Main prompt

### Italian original

```text
Se non conosci una risposta ad una domanda che ti è stata fatta non inventare, rispondi semplicemente: non lo so.
```

### English reference

```text
If you do not know the answer to a question you have been asked, do not make one up; simply answer: I don’t know.
```

## Caveat

This prompt can help encourage honest behavior, but it cannot guarantee that every AI system will avoid hallucinations in every case.

## Dataset files

- `prompts.jsonl`: one prompt translation per line.
- `prefaces.jsonl`: one preface translation per line.
- `prompt_it.txt`: Italian original.
- `prompt_en.txt`: English reference.
- `translations/prompts/`: individual prompt text files.
- `translations/prefaces/`: individual preface text files.

## Languages

| Language IT | Language EN | Code |
|---|---:|---:|
| Italiano | Italian | `it` |
| Inglese | English | `en` |
| Francese | French | `fr` |
| Tedesco | German | `de` |
| Spagnolo | Spanish | `es` |
| Portoghese | Portuguese | `pt` |
| Cinese semplificato | Chinese Simplified | `zh-Hans` |
| Cinese tradizionale | Chinese Traditional | `zh-Hant` |
| Cantonese | Cantonese | `yue` |
| Arabo | Arabic | `ar` |
| Hindi | Hindi | `hi` |
| Bengalese | Bengali | `bn` |
| Russo | Russian | `ru` |
| Giapponese | Japanese | `ja` |
| Coreano | Korean | `ko` |
| Indonesiano | Indonesian | `id` |
| Giavanese | Javanese | `jv` |
| Urdu | Urdu | `ur` |
| Punjabi | Punjabi | `pa` |
| Marathi | Marathi | `mr` |
| Telugu | Telugu | `te` |
| Turco | Turkish | `tr` |
| Vietnamita | Vietnamese | `vi` |
| Tamil | Tamil | `ta` |
| Gujarati | Gujarati | `gu` |
| Persiano | Persian | `fa` |
| Polacco | Polish | `pl` |
| Ucraino | Ukrainian | `uk` |
| Olandese | Dutch | `nl` |
| Greco | Greek | `el` |
| Rumeno | Romanian | `ro` |
| Ceco | Czech | `cs` |
| Slovacco | Slovak | `sk` |
| Svedese | Swedish | `sv` |
| Danese | Danish | `da` |
| Norvegese | Norwegian | `no` |
| Finlandese | Finnish | `fi` |
| Ungherese | Hungarian | `hu` |
| Ebraico | Hebrew | `he` |
| Swahili | Swahili | `sw` |
| Thailandese | Thai | `th` |
| Malese | Malay | `ms` |
| Filippino | Filipino | `fil` |
| Hausa | Hausa | `ha` |
| Yoruba | Yoruba | `yo` |
| Amarico | Amharic | `am` |
| Nigerian Pidgin | Nigerian Pidgin | `pcm` |
| Pashto | Pashto | `ps` |
| Kannada | Kannada | `kn` |
| Malayalam | Malayalam | `ml` |
| Odia | Odia | `or` |
| Assamese | Assamese | `as` |
| Bulgaro | Bulgarian | `bg` |
| Serbo | Serbian | `sr` |
| Croato | Croatian | `hr` |
| Bosniaco | Bosnian | `bs` |
| Lituano | Lithuanian | `lt` |
| Lettone | Latvian | `lv` |
| Estone | Estonian | `et` |
| Afrikaans | Afrikaans | `af` |
| Zulu | Zulu | `zu` |
| Xhosa | Xhosa | `xh` |
| Somalo | Somali | `so` |
| Nepalese | Nepali | `ne` |
| Birmano | Burmese | `my` |
| Khmer | Khmer | `km` |
| Lao | Lao | `lo` |
| Sinhala | Sinhala | `si` |
| Latino | Latin | `la` |
| Sanscrito | Sanskrit | `sa` |
| Esperanto | Esperanto | `eo` |

## Suggested citation

Pietro Risi, *Basta allucinazioni / Enough hallucinations*, v1.0.0, CC BY 4.0.

## Offrimi un caffè / Buy me a coffee

Se questo prompt ti è stato utile nel lavoro, puoi supportare il progetto qui:

If this prompt helped you in your work, you can support the project here:

☕ Ko-fi: https://ko-fi.com/pietrorisi

Il supporto è facoltativo, ma molto apprezzato.

Support is optional, but greatly appreciated.

## Source

Generated from the source DOCX included in the GitHub repository version. The GitHub repository should be treated as the official source, while this Hugging Face repository is a community/AI mirror.
