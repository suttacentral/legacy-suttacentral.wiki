# Introduction

This page gives general guidelines for transforming a text from its original format for use on SuttaCentral. Obviously the exact process will vary tremendously depending on the original format. Since the process is complex and wuill vary for each case, Suttacentral is happy to offer what assistance we can. But of course, we appreciate it if helpers show initiative and resourcefulness!

## Identification

* **Identify what texts exist in the relevant language.**

* **Assess the quality of the translations.** We take Ven Bodhi's English translations as the gold standard, and aim to accomplish similar goals of fidelity and readability. Rarely are these two things found in a well balanced form. We prefer translations directly from the original. If translations are made from the English, we prefer from Bodhi rather than Thanissaro.

## Copyright

* **Determine the copyright status of the translation.** Generally speaking, original texts are not subject to copyright, but translations are generally regarded as being so subject. If the licence allows reproduction there is no problem; if not, we get in touch with the copyright holder and ask for permission. We must ensure that appropriate copyright notice is included with the translation.

## Sources

* **Obtain source files for digital texts.** These will often be HTML webpages. In some cases they may be pdfs, Word documents, and so on.

* **Type or OCR printed texts.** In some cases the translations may only exist as printed texts. In such cases we will create digital files from these. This will be either via OCR or by typing afresh. We can use outsourcing services to do this.

* **Determine encoding.** SuttaCentral is in Unicode (UTF8). If the source file is not UTF8 we find out how to convert the encoding.

* **Determine structure of files.** Hopefully the files will have a meaningful structure, with marked up headings and the like. Often this will be not properly semantic, as we usually find with HTML, however it is often possible to programmatically convert it to semantic HTML. The main thing is that there should be something in the files that indicates the heading, verses, uddanas, and other structural elements. If not, these must be added.

## Tools

SuttaCentral has developed a range of tools to help with this process. See suttacentral.net/tools. 

Programmers will of course use whatever tools they are used to. For others, we recommend using a good text editor, such as Sublime Text, Notepad ++, Geany, Kate, etc.

It is not necessary to be a programmer to prepare these texts, however a reasonable facility with IT is required. Regular Expressions are a wonderful way to make large scale changes on massive bodies of text.

## Conversion

* **Basics.** Run scripts to convert to Unicode if necessary. In the case of Word documents, we need to clean all the cruft, using HTML tidy and other tools. 



