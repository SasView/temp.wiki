\<html\>\<body\>\<h1 id=\"UnicodeSupportinTrac\"\>Unicode Support in
Trac\</h1\>

\<div class=\"wiki-toc\"\>\<h4\>Table of Contents\</h4\>

-   [Index](TracGuide)
-   [Installation](TracInstall)
-   [Customization](TracInterfaceCustomization)
-   [Plugins](TracPlugins)
-   [Upgrading](TracUpgrade)
-   [Configuration](TracIni)
-   [Administration](TracAdmin)
-   [Backup](TracBackup)
-   [Logging](TracLogging)
-   [Permissions](TracPermissions)
-   [The Wiki](TracWiki)
-   [Wiki Formatting](WikiFormatting)
-   [Timeline](TracTimeline)
-   [Repository Browser](TracBrowser)
-   [Revision Log](TracRevisionLog)
-   [Changesets](TracChangeset)
-   [Tickets](TracTickets)
-   [Workflow](TracWorkflow)
-   [Roadmap](TracRoadmap)
-   [Ticket Queries](TracQuery)
-   [Batch Modify](TracBatchModify)
-   [Reports](TracReports)
-   [RSS Support](TracRss)
-   [Notification](TracNotification)

\</div\>

Trac stores all text using UTF-8 encoding, including text in tickets and
wiki pages. Internal processing of text uses true Unicode
representations.

As such, it supports most (all?) commonly used character encodings.

If the default encoding in your source code repository is not UTF-8, you
can specify it in the
[trac.ini](http://trac.sasview.org/wiki/TracIni#trac-section) , for
example:

    default_charset = gbk

You also must make sure that your [\<span
class=\"icon\"\>​\</span\>database
backend](http://trac.edgewall.org/intertrac/DatabaseBackend "DatabaseBackend in Trac project trac")
stores its data in UTF-8; otherwise strange things will happen.

To convert your database to UTF-8, the easiest way is to dump the
database, convert the dump into UTF-8 and then import the converted dump
back into the database.\<br /\> You can use [\<span
class=\"icon\"\>​\</span\>iconv](http://www.gnu.org/software/libiconv/documentation/libiconv/iconv.1.html)
to convert the dump.

\<h2 id=\"Examples\"\>Examples\</h2\> \<h3 id=\"Arabic\"\>Arabic\</h3\>

تراك يقوم بحفظ كل الكلمات باستخدام صيغة UTF-8، بما في ذلك الكلمات
المستخدمة في صفحات التيكت والويكي.

\<h3 id=\"Bulgarian\"\>Bulgarian\</h3\>

Българският език работи ли?

\<h3 id=\"Česky\"\>Česky\</h3\>

Čeština v kódování UTF-8, žádný problém.

\<h3 id=\"Chinese\"\>Chinese\</h3\>

Traditional: 繁體中文, 漢字測試; Simplified: 简体中文，汉字测试

\<h3 id=\"Croatian\"\>Croatian\</h3\>

Ako podržava srpski i slovenski mora podržavati i Hrvatski - čćžšđ ČĆŽŠĐ

\<h3 id=\"English\"\>English\</h3\>

Yes indeed, Trac supports English. Fully.

\<h3 id=\"Français\"\>Français\</h3\>

Il est possible d\'écrire en Français : à, ç, û, ...

\<h3 id=\"German\"\>German\</h3\>

Trac-Wiki muß auch deutsche Umlaute richtig anzeigen: ö, ä, ü, Ä, Ö, Ü;
und das scharfe ß

\<h3 id=\"Greek\"\>Greek\</h3\>

Τα Ελληνικά υποστηρίζονται επαρκώς επίσης.

\<h3 id=\"Hebrew\"\>Hebrew\</h3\>

אני יכול לאכול זכוכית וזה לא מזיק לי

\<h3 id=\"Hindi\"\>Hindi\</h3\>

अब हिन्दी में।

\<h3 id=\"Hungarian\"\>Hungarian\</h3\>

Árvíztűrő tükörfúrógép

\<h3 id=\"Icelandic\"\>Icelandic\</h3\>

Ævar sagði við ömmu sína: Sjáðu hvað ég er stór!

\<h3 id=\"Japanese\"\>Japanese\</h3\>

漢字 ひらがな カタカナ ﾊﾝｶｸｶﾅ 日本語試験

\<h3 id=\"Korean\"\>Korean\</h3\>

이번에는 한글로 써보겠습니다. 잘 보이나요? 한글

\<h3 id=\"Latvian\"\>Latvian\</h3\>

Latviešu valoda arī strādā!

\<h3 id=\"Lithuanian\"\>Lithuanian\</h3\>

Sudalyvaukime ir mes. Ar veikia lietuviškos raidės? ąčęėįšųūž ĄČĘĖĮŠŲŪŽ
Žinoma, kad veikia \<img
src=\"http://trac.sasview.org/chrome/wikiextras-icons-16/smiley.png\"
style=\"vertical-align: text-bottom\" alt=\":)\" /\> Kas tie mes?

\<h3 id=\"PersianFarsi\"\>Persian (Farsi)\</h3\>

این یک متن فارسی است ولی امکان نوشتن مستقیم فارسی نیست چون حالت متن از
راست به چپ و جود ندارد برای فارسی نوشتن باید از HTML استفاده کنید.

\<div dir=\"rtl\"\> \</div\>

این نمونه یک متن از راست به چپ فارسی است که در HTML نوشته شده تا اعداد
12345 و حروف لاتین ABCDEF در محل خودشان نمایش داده شوند.

\<h3 id=\"Polish\"\>Polish\</h3\>

Pchnąć w tę łódź jeża lub osiem skrzyń fig; Nocna gżegżółka zawsze
dzienną przekuka.

\<h3 id=\"Portuguese\"\>Portuguese\</h3\>

É possível guardar caracteres especias da língua portuguesa, incluindo o
símbolo da moeda européia \'€\', trema \'ü\', crase \'à\', agudos
\'áéíóú\', circunflexos \'âêô\', til \'ãõ\', cedilha \'ç\', ordinais
\'ªº\', grau \'°¹²³\'.

\<h3 id=\"Russian\"\>Russian\</h3\>

Проверка русского языка: кажется работает... И буква \"ё\" есть...

\<h3 id=\"Serbian\"\>Serbian\</h3\>

Podržan, uprkos činjenici da se za njegovo pisanje koriste чак два
алфабета.

\<h3 id=\"Slovenian\"\>Slovenian\</h3\>

Ta suhi škafec pušča vodo že od nekdaj!

\<h3 id=\"Spanish\"\>Spanish\</h3\>

Esto es un pequeño texto en Español, donde el veloz murciélago hindú
comía cardlllo y kiwi

\<h3 id=\"Swedish\"\>Swedish\</h3\>

Räven raskar över isen med luva på.

\<h3 id=\"Thai\"\>Thai\</h3\>

Trac แสดงภาษาไทยได้อย่างถูกต้อง!

\<h3 id=\"Ukrainian\"\>Ukrainian\</h3\>

Перевірка української мови...

\<h3 id=\"Urdu\"\>Urdu\</h3\>

ٹریک اردو بھی سپورٹ کرتا ہے۔

\<h3 id=\"Vietnamese\"\>Vietnamese\</h3\>

Viết tiếng Việt cũng được.

\</body\>\</html\>
