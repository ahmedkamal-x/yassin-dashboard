# YASSIN DASHBOARD

A new-tab dashboard for Chrome and other Chromium browsers: the clock, date, weather, prayer times, the Quran, news, gold and currency rates, tasks and more, on one page. Arabic and English, with Egyptian prices, radio and news sources built in.

A Manifest V3 extension that replaces the new tab page. Newest version on [Releases](https://github.com/ahmedkamal-x/yassin-dashboard/releases).

## What a new tab shows

One bar with the clock, the Gregorian and Hijri date, the weather, and the next prayer with a live countdown. Under it, tiles you can drag, resize and hide. Layouts are saved, and the desktop and mobile arrangements are separate.

## Features

**Prayer times and adhan.** Calculated inside the extension from your coordinates, with no prayer-times service. Pick a country and city, or use the device location. The next prayer and its countdown stay on the bar, the extension icon shows the minutes left, and a notification plays the full adhan or a short takbir.

**Quran.** 26 reciters, murattal and mujawwad, one surah at a time or continuous. A bookmark saves the surah and ayah you stopped at, and resume returns there for reciters whose audio plays ayah by ayah. A continuous stream cannot be resumed from a bookmark.

**Azkar.** Morning and evening azkar with a counter for each dhikr and a progress bar, kept per day.

**Weather.** Current conditions from Open-Meteo for your city. Tap for the high and low, humidity, wind, the next days and the time of the last update.

**Currencies and gold.** Dollar, euro and Saudi riyal, plus gold at 24, 21 and 18 karat and the gold pound. Buy and sell rates from banks and traders, refreshed every five minutes, with a gold chart for today, 30 days or the months available. Prices come from Daleelak and the gold history from Dahab Misr. They are indicative, not investment advice.

**News.** BBC Arabic, CNN Arabic, Al Jazeera Net or Youm7, whichever you pick.

**Sports.** CNN Arabic headlines, plus fixtures, results and live scores in Cairo time from ESPN for the big European leagues, the Champions League, the CAF Champions League and the Saudi league. The Egyptian league and the Egypt Cup open FilGoal.

**Radio.** Egyptian stations from the public Radio Browser directory, a verified built-in list when the directory cannot be reached, and Quran reciter streams. A stream address can also be added by hand.

**Everyday tiles.** Daily tasks, appointments with a reminder before each one, notes that save themselves, and a shortcut grid you can edit.

**Water and Ramadan.** A water reminder and cup counter with a daily goal and active hours. A Ramadan card counts down to the month and shows the nearest recommended fasting days by Hijri date.

**Speed test.** A manual download, upload and latency test on Cloudflare's speed service, using up to about 25 MB per run.

**Focus.** Focus mode hides everything but the clock and the date, and the 25/5 focus timer keeps running while it is on.

## Layout and look

- Drag a tile by its handle, move it with the arrows, and pick its size (mini, tall, wide, or as tall as its content) from the menu inside it.
- Hide the tiles you do not use, and save layouts to return to later.
- Light and dark, plus ready themes (navy and gold, calm dark), with accent and text colours.
- 14 Arabic font families are bundled, so they work without being installed.
- Nature and Islamic backgrounds, including Ramadan wallpapers, with blur, motion, and an automatic change every 15, 30 or 60 minutes, or every two hours.
- Arabic and English interface, right to left in Arabic.

## Install

1. Download the ZIP of the newest release from Releases and unzip it into a folder you keep.
2. Open chrome://extensions, or edge://extensions in Edge, and turn on Developer mode.
3. Press Load unpacked and choose the folder that contains manifest.json.
4. Open a new tab.

Chrome 111 or newer.

## Updating

A ZIP install does not update itself. When a new tab opens, the dashboard checks the version file in this repository at most once every six hours and shows a notice with the download link when a newer version is out. Export a backup from Settings first, unzip the new version over the old folder, then press Reload on chrome://extensions. Your data lives in Chrome's local extension storage, so do not remove the extension from Chrome's settings.

## Compatibility

Built and checked on desktop Chrome. Other Chromium browsers such as Edge load it the same way. The Orion browser on iPhone and iPad can install Chrome extensions from a ZIP, as [Kagi's guide](https://help.kagi.com/orion/browser-extensions/ios-ipados-extensions.html) describes, but this release has not been checked there.

## Data and privacy

There is no account and no sign-in. Settings, tasks, notes and the Quran bookmark stay in Chrome's local extension storage on your device. A feature you turn on sends requests to the service behind it, for example the city name to Open-Meteo, or a stream address to a radio station. No usage data or analytics are sent. The extension declares these hosts:

- Open-Meteo: weather and city lookup.
- alquran.cloud and the Islamic Network CDN: Quran audio.
- Unsplash: background images.
- Radio Browser and the radio stream hosts: station list and playback.
- Daleelak and Dahab Misr: currency and gold prices.
- BBC Arabic, CNN Arabic, Al Jazeera Net and Youm7: news feeds.
- ESPN: sports fixtures, results and scores.
- Cloudflare: internet speed test.
- GitHub: this repository, for the version check.

Radio streams and news feeds belong to third parties and can stop working or refuse to play in the browser.

## Fonts

The bundled fonts are used under the SIL Open Font License, and their licence files ship with the extension in fonts/ and FONT-LICENSES.md.

## بالعربي

**ياسين داشبورد** لوحة تفتح مع كل تبويب جديد في كروم: الساعة والتاريخ الميلادي والهجري والطقس ومواقيت الصلاة والعدّاد في شريط واحد، وتحته شرائح للقرآن والأذكار والمهام والمواعيد والملاحظات والاختصارات والمياه ورمضان والأخبار والرياضة والعملات والذهب والراديو وقياس سرعة الإنترنت.

- **مواقيت الصلاة** تُحسب داخل الإضافة من موقعك، بدون خدمة خارجية، مع أذان كامل أو تكبير قصير، وشعار الإضافة يعرض دقائق الصلاة القادمة.
- **القرآن** ٢٦ قارئًا، مرتل ومجوّد، سورة واحدة أو تشغيل متصل. العلامة تحفظ السورة والآية، و«أكمل التلاوة» يرجّعك لها مع القراء اللي صوتهم آية آية، والبث المتصل ما ينفعش يترجع من علامة.
- **العملات والذهب** الدولار واليورو والريال، والذهب عيار ٢٤ و٢١ و١٨ والجنيه الذهب، مع رسم بياني للذهب. الأسعار استرشادية من دليلك وليست نصيحة استثمارية.
- **الأخبار والرياضة** بي بي سي عربي، سي إن إن عربي، الجزيرة نت، اليوم السابع، ونتائج المباريات.
- **الراديو** محطات مصرية وقنوات القرآن، مع إمكانية إضافة رابط بث.
- **التخصيص** اسحب الشرائح ورتّبها وغيّر مقاساتها، ثيمات جاهزة، ١٤ خطًا عربيًا مدمجًا، خلفيات طبيعية وإسلامية، وواجهة عربية أو إنجليزية.
- **الخصوصية** لا حساب ولا تسجيل. الإعدادات والمهام والملاحظات محفوظة في تخزين كروم المحلي على جهازك، وكل ميزة بتتواصل بس مع الخدمة اللي بتشتغل عليها، زي الطقس أو الراديو أو الأسعار.

**التثبيت:** نزّل ملف ZIP من صفحة الإصدارات وفك ضغطه، ثم افتح chrome://extensions وفعّل «وضع المطوّر»، واضغط «تحميل إضافة غير مضغوطة» واختر المجلد اللي فيه manifest.json.

**التحديث:** النسخ المثبتة من ZIP ما بتتحدّثش لوحدها. اللوحة بتفحص ملف الإصدار في المستودع عند فتح تبويب جديد، بحد أقصى مرة كل ست ساعات، وبتظهر تنبيه برابط التحميل لو فيه نسخة أحدث. صدّر نسخة احتياطية من الإعدادات قبل التحديث، وبعدين فك ضغط النسخة الجديدة واضغط «إعادة التحميل» في صفحة الإضافات.

**التوافق:** متجرّبة على كروم على الكمبيوتر. متصفح Orion على الآيفون والآيباد بيثبّت إضافات كروم من ملف ZIP، لكن النسخة دي ما اتجربتش عليه.
