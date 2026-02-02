
Traverba Translator


Goal
Build a translation offline app on iOS and Android device. Use Flutter to run it. Provide the low latency and high performance results

User Story
As a user, after the app open, I can two menu items. OCR Demo. Conversation Demo
As a user, when I choose OCR Demo, I can choose the target language to translation and upload a image to extract the data to translate
As a user, for OCR demo, after the engine finish to process, It will the translation result on the the image with white background. The position of the translation is similar with the position of the original text position
As a user, I can only to choose the supported Language list for the translation model to translate the text.

As a user, when I choose Conversation Demo. I can choose two different languages and also one button for recording and toggle button to switch input language for recongizing. The top section is the history list. The bottom section is the control panel for recording and switch languages for audio input language and translation language
As a user, for Conversation Demo, I hold the recording button to record my voice. After release the button, it will process my voice to handle the translation and show at the bottom.
As a user, for Conversation Demo, after recognised the audio, i can see one translation history record in the history list. The item should show the audio’s transcribe result and the translation result. 
As a user, I can only to choose the supported Language list overlapping between Fun-ASR-Nano-2512 and HY-MT1.5-1.8B. 

Tech Stack

- Use executorch for loading model
- Use silero-vad 6.2 for detecting VAD
- Use fun-asr-nano-2512 for ASR detection
- Use PaddleOCR-VL-1.5 for data extraction from the image
- Use HY-MT1.5-1.8B for translation

Support language for Fun-ASR-Nano-25121.  **Arabic**
2.  **Bulgarian**
3.  **Cantonese**
4.  **Chinese**
5.  **Croatian**
6.  **Czech**
7.  **Danish**
8.  **Dutch**
9.  **English**
10. **Estonian**
11. **Filipino**
12. **Finnish**
13. **Greek**
14. **Hindi**
15. **Hungarian**
16. **Indonesian**
17. **Irish**
18. **Japanese**
19. **Korean**
20. **Latvian**
21. **Lithuanian**
22. **Malay**
23. **Maltese**
24. **Polish**
25. **Portuguese**
26. **Romanian**
27. **Slovak**
28. **Slovenian**
29. **Swedish**
30. **Thai**
31. **Vietnamese**

Supported Language for PaddleOCR-VL-1.5 

Abkhazian
Adyghe
Afrikaans
Albanian
Angika
Arabic
Avar
Azerbaijani
Balochi
Bashkir
Basque
Belarusian
Bengali*
Bhojpuri
Bihari
Bosnian
Bulgarian
Buryat
Catalan
Chechen
China’s Tibetan script*
Chinese
Chuvash
Croatian
Czech
Danish
Dargin
Dutch
English
Estonian
Finnish
French
Galician
German
Greek
Haryanvi
Hindi
Hungarian
Icelandic
Indonesian
Ingush
Irish
Italian
Japanese
Kabardian
Kalmyk
Karakalpak
Kazakh
Komi
Konkani
Korean
Kurdish
Kyrgyz
Lak
Latin
Latvian
Lezgin
Lithuanian
Luxembourgish
Macedonian
Magahi
Maithili
Malay
Malian
Maltese
Maori
Marathi
Moldovan
Mongolian
Nepali
Newari
Norwegian
Occitan
Ossetian
Pali
Pashto
Persian
Polish
Portuguese
Quechua
Romanian
Romansh
Russian
Sakha
Sanskrit
Santali
Serbian (Cyrillic)
Serbian (Latin)
Sindhi
Slovak
Slovenian
Spanish
Swahili
Swedish
Tabasaran
Tagalog
Tajik
Tamil
Tatar
Telugu
Thai
Turkish
Tuvan
Udmurt
Ukrainian
Urdu
Uyghur
Uzbek
Vietnamese
Welsh


Supported Language of HY-MT1.5-1.8BChinese
English
French
Portuguese
Spanish
Japanese
Turkish
Russian
Arabic
Korean
Thai
Italian
German
Vietnamese
Malay
Indonesian
Filipino
Hindi
Traditional Chinese
Polish
Czech
Dutch
Khmer
Burmese
Persian
Gujarati
Urdu
Telugu
Marathi
Hebrew
Bengali
Tamil
Ukrainian
Tibetan
Kazakh
Mongolian
Uyghur
Cantonese

Reference Link
https://github.com/pytorch/executorch
https://github.com/FunAudioLLM/Fun-ASR
https://huggingface.co/PaddlePaddle/PaddleOCR-VL-1.5
https://huggingface.co/tencent/HY-MT1.5-1.8B
https://github.com/snakers4/silero-vad