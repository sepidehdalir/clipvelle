# Clipvelle Arabic storefront draft

Status: copy and creative brief only. Same iOS app and one-time Pro entitlement. Not uploaded or published.

| Field | Proposed Arabic |
| --- | --- |
| Name (24/30) | Clipvelle: فيديو إلى MP3 |
| Subtitle (25/30) | استخراج الصوت وقص المقاطع |
| Keywords (95/100 UTF-8 bytes) | محول,تحويل,حفظ,ملفات,تسجيل الشاشة,بدون إنترنت,MP4,M4A,WAV |

## Description opening

استخرج الصوت من فيديو محفوظ على جهازك، وحدِّد الجزء الذي تريد الاحتفاظ به، ثم استمع إليه قبل الحفظ. جرّب تحويل فيديو واحد واستمع إلى النتيجة داخل التطبيق مجانًا. يتيح لك Clipvelle Pro حفظ الصوت ومشاركته بصيغة MP3 أو M4A أو WAV بعملية شراء واحدة، دون اشتراك.

## Screenshot sequence

Use real device captures from the Arabic build. Keep the captions separate from the app UI; use large, legible Arabic type. Test the reading order with Latin file formats and filenames.

1. **حوّل الفيديو إلى MP3**. Show the actual result in the app. Put **حفظ الملف مع Pro** next to the save benefit. Do not imply that saving is free.
2. **احتفظ بالجزء الذي تريده**. Show a real start/end selection on the timeline. Check the time values and waveform direction; an RTL layout must not reverse time semantics.
3. **استمع قبل الحفظ**. Show the in-app free preview without a save CTA implying entitlement.
4. **احفظ وشارك مع Pro**. Show the verified Files save/share result. Do not show two independently named MP3s until that flow passes the physical device test.

## First set of interface labels

| Meaning | Arabic draft |
| --- | --- |
| Choose a video | اختر فيديو |
| Listen to preview | استمع إلى المعاينة |
| Start time | وقت البداية |
| End time | وقت النهاية |
| Save audio | احفظ الصوت |
| Restore purchases | استعادة المشتريات |
| One-time purchase, no subscription | شراء مرة واحدة، دون اشتراك |

These are translation candidates, not application resource keys. Map them to existing keys before integrating. Test Arabic mixed with MP3/M4A/WAV, file names, timecodes, Dynamic Type, VoiceOver, preview availability and the Pro purchase/restore screen. Preserve the original English behavior and purchase terms.

## Search evidence and decisions

Test “تحويل الفيديو إلى MP3”, “استخراج الصوت من الفيديو” and “تحويل تسجيل الشاشة إلى MP3” as separate search intents. Public storefront listings in the [UAE](https://apps.apple.com/ae/app/id6749569153) and [Saudi Arabia](https://apps.apple.com/sa/app/id1336513271) use the first two phrases; this is language evidence, not query volume or current ranking. The third is a hypothesis. Apple lists Arabic for both markets and specifies a [100-byte keyword field](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information). Do not target downloads from third-party video platforms. Use a dedicated keyword-based product page only when the screenshots and localized journey are verified.
