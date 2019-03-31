Unicode Support in Trac {#UnicodeSupportinTrac}
=======================

::: {.wiki-toc}
#### Table of Contents

-   [Index](http://trac.sasview.org/wiki/TracGuide){.False}
-   [Installation](http://trac.sasview.org/wiki/TracInstall){.False}
-   [Customization](http://trac.sasview.org/wiki/TracInterfaceCustomization){.False}
-   [Plugins](http://trac.sasview.org/wiki/TracPlugins){.False}
-   [Upgrading](http://trac.sasview.org/wiki/TracUpgrade){.False}
-   [Configuration](http://trac.sasview.org/wiki/TracIni){.False}
-   [Administration](http://trac.sasview.org/wiki/TracAdmin){.False}
-   [Backup](http://trac.sasview.org/wiki/TracBackup){.False}
-   [Logging](http://trac.sasview.org/wiki/TracLogging){.False}
-   [Permissions](http://trac.sasview.org/wiki/TracPermissions){.False}
-   [The Wiki](http://trac.sasview.org/wiki/TracWiki){.False}
-   [Wiki
    Formatting](http://trac.sasview.org/wiki/WikiFormatting){.False}
-   [Timeline](http://trac.sasview.org/wiki/TracTimeline){.False}
-   [Repository
    Browser](http://trac.sasview.org/wiki/TracBrowser){.False}
-   [Revision Log](http://trac.sasview.org/wiki/TracRevisionLog){.False}
-   [Changesets](http://trac.sasview.org/wiki/TracChangeset){.False}
-   [Tickets](http://trac.sasview.org/wiki/TracTickets){.False}
-   [Workflow](http://trac.sasview.org/wiki/TracWorkflow){.False}
-   [Roadmap](http://trac.sasview.org/wiki/TracRoadmap){.False}
-   [Ticket Queries](http://trac.sasview.org/wiki/TracQuery){.False}
-   [Batch Modify](http://trac.sasview.org/wiki/TracBatchModify){.False}
-   [Reports](http://trac.sasview.org/wiki/TracReports){.False}
-   [RSS Support](http://trac.sasview.org/wiki/TracRss){.False}
-   [Notification](http://trac.sasview.org/wiki/TracNotification){.False}
:::

Trac stores all text using UTF-8 encoding, including text in tickets and
wiki pages. Internal processing of text uses true Unicode
representations.

As such, it supports most (all?) commonly used character encodings.

If the default encoding in your source code repository is not UTF-8, you
can specify it in the
[trac.ini](http://trac.sasview.org/wiki/TracIni#trac-section){.wiki},
for example:

``` {.wiki}
default_charset = gbk
```

You also must make sure that your [[​]{.icon}database
backend](http://trac.edgewall.org/intertrac/DatabaseBackend "DatabaseBackend in Trac project trac"){.ext-link}
stores its data in UTF-8; otherwise strange things will happen.

To convert your database to UTF-8, the easiest way is to dump the
database, convert the dump into UTF-8 and then import the converted dump
back into the database.\
You can use
[[​]{.icon}iconv](http://www.gnu.org/software/libiconv/documentation/libiconv/iconv.1.html){.ext-link}
to convert the dump.

Examples {#Examples}
--------

### Arabic {#Arabic}

تراك يقوم بحفظ كل الكلمات باستخدام صيغة UTF-8، بما في ذلك الكلمات
المستخدمة في صفحات التيكت والويكي.

### Bulgarian {#Bulgarian}

Българският език работи ли?

### Česky {#Česky}

Čeština v kódování UTF-8, žádný problém.

### Chinese {#Chinese}

Traditional: 繁體中文, 漢字測試; Simplified: 简体中文，汉字测试

### Croatian {#Croatian}

Ako podržava srpski i slovenski mora podržavati i Hrvatski - čćžšđ ČĆŽŠĐ

### English {#English}

Yes indeed, Trac supports English. Fully.

### Français {#Français}

Il est possible d\'écrire en Français : à, ç, û, ...

### German {#German}

Trac-Wiki muß auch deutsche Umlaute richtig anzeigen: ö, ä, ü, Ä, Ö, Ü;
und das scharfe ß

### Greek {#Greek}

Τα Ελληνικά υποστηρίζονται επαρκώς επίσης.

### Hebrew {#Hebrew}

אני יכול לאכול זכוכית וזה לא מזיק לי

### Hindi {#Hindi}

अब हिन्दी में।

### Hungarian {#Hungarian}

Árvíztűrő tükörfúrógép

### Icelandic {#Icelandic}

Ævar sagði við ömmu sína: Sjáðu hvað ég er stór!

### Japanese {#Japanese}

漢字 ひらがな カタカナ ﾊﾝｶｸｶﾅ 日本語試験

### Korean {#Korean}

이번에는 한글로 써보겠습니다. 잘 보이나요? 한글

### Latvian {#Latvian}

Latviešu valoda arī strādā!

### Lithuanian {#Lithuanian}

Sudalyvaukime ir mes. Ar veikia lietuviškos raidės? ąčęėįšųūž ĄČĘĖĮŠŲŪŽ
Žinoma, kad veikia
![:)](http://trac.sasview.org/chrome/wikiextras-icons-16/smiley.png) Kas
tie mes?

### Persian (Farsi) {#PersianFarsi}

این یک متن فارسی است ولی امکان نوشتن مستقیم فارسی نیست چون حالت متن از
راست به چپ و جود ندارد برای فارسی نوشتن باید از HTML استفاده کنید.

::: {dir="rtl"}
:::

این نمونه یک متن از راست به چپ فارسی است که در HTML نوشته شده تا اعداد
12345 و حروف لاتین ABCDEF در محل خودشان نمایش داده شوند.

### Polish {#Polish}

Pchnąć w tę łódź jeża lub osiem skrzyń fig; Nocna gżegżółka zawsze
dzienną przekuka.

### Portuguese {#Portuguese}

É possível guardar caracteres especias da língua portuguesa, incluindo o
símbolo da moeda européia \'€\', trema \'ü\', crase \'à\', agudos
\'áéíóú\', circunflexos \'âêô\', til \'ãõ\', cedilha \'ç\', ordinais
\'ªº\', grau \'°¹²³\'.

### Russian {#Russian}

Проверка русского языка: кажется работает... И буква \"ё\" есть...

### Serbian {#Serbian}

Podržan, uprkos činjenici da se za njegovo pisanje koriste чак два
алфабета.

### Slovenian {#Slovenian}

Ta suhi škafec pušča vodo že od nekdaj!

### Spanish {#Spanish}

Esto es un pequeño texto en Español, donde el veloz murciélago hindú
comía cardlllo y kiwi

### Swedish {#Swedish}

Räven raskar över isen med luva på.

### Thai {#Thai}

Trac แสดงภาษาไทยได้อย่างถูกต้อง!

### Ukrainian {#Ukrainian}

Перевірка української мови...

### Urdu {#Urdu}

ٹریک اردو بھی سپورٹ کرتا ہے۔

### Vietnamese {#Vietnamese}

Viết tiếng Việt cũng được.
