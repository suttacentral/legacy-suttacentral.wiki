## Introduction

This page gives general guidelines for transforming a text from its original format for use on SuttaCentral. Obviously the exact process will vary tremendously depending on the original format. Since the process is complex and will vary for each case, Suttacentral is happy to offer what assistance we can. But of course, we appreciate it if helpers show initiative and resourcefulness!

There is a complementary description of the process of preparing texts that you may find at [suttacentral.net/tools](http://suttacentral.net/tools).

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

It is not necessary to be a programmer to prepare these texts, however a reasonable facility with IT is required. [Regular Expressions](http://www.regular-expressions.info/) are a wonderful way to make large scale changes on massive bodies of text.

## Conversion

* **Basics.** Run scripts to convert to Unicode if necessary. In the case of Word documents, poorly formatted HTML and the like, we need to clean all the cruft, using HTML tidy and other tools. Sujato and Nandiya have experience doing this.

* **Create HTML.** Each text for SuttaCentral must be in completely clean and semantic HTML. Please follow to the letter the template given [here](https://github.com/suttacentral/suttacentral/wiki/HTML-template-for-SC-texts). This means **NO** inline styles and the like, no new lines except on block level elements, no using `<br>` tags to make paragraphs, and so on. Also note that we use exclusively HTML5, so don't use `<br/>`, `<hr/>` and other deprecated forms. 

## Marked up references

In many cases reference data is included as plain text in a sutta file. This will typically include such things as the page number of the printed edition, and so on. In some cases there are several kinds of reference data in one text. For SuttaCentral all such reference data is marked up using distinct classes. 

If your text uses a common form of reference, for example the page numbers of the PTS or Wisdom publications editions, then use an existing tag. If it is unique, then assign your own class for the tag. 

So, let us assume this is the same as a text published by the Pali Text Society `<a class="pts">45</a>` or one published by Wisdom `<a class="wp">5</a>`. If it is a unique case then assign some meaningful class to it, such as the initials of the author `<a class="rp">34</a>`. That's all you have to do in the text itself. 

Note that the numbers will be absolutely positioned, which means that it doesn't matter where they occur in the line, they will appear in the correct place in the margin. If you are unsure how to use the tags, consult with us. 

In addition to using the tags, maintain a separate list of all the tags you use. That list should consist of pairs with the tag and a description of the tag. This informs us how exactly the tag is used, and the description can also be inserted as extra information in the text. For example:

    wp    Paragraph number in the Wisdom Publications edition.
    rp    Section number in the Random Person edition.

### Technical details for reference tags markup

A new paragraph number class has to be registered in three files:
 
* css/utf8.css
* css/text/paragraph-num.scss (Once or twice if you want custom color/position)
* js/sc_init.js (twice: One for the class: title pair, another above that in the big css selector called marginClasses).

We'd like to do a more unified scheme where the details are defined only once (presumably in JSON) but that's how it works at the moment.

The 'canonical' way of markup for paragraph numbers is this:

`<a class="bps" id="bps1"></a>`

A little bit of magic happens where the content of "id" has the class name stripped off (so it becomes just 1) and used as the text value, then you use the css `:before` for the prefix:

`<a class="bps" id="bps1">1</a>`

If the magic can't happen because the id does not start with the class, eg:

`<a class="pnum" id="BPS1"></a>`

Then it will use the id as-is for the text content:

`<a class="pnum" id="BPS1">BPS1</a>`

It will also automatically insert a title tag, if an entry is found in sc_init.js, in the list of class names to titles mapping. This saves needing to duplicate the title tag and means the title is only defined once.

## Niceties

Texts in SuttaCentral are distinguished by attention to detail in all matters of presentation. Take the time and care to ensure that the texts you are working on meet our standard. 

* **Punctuation.** Ensure all punctuation is correct. Main examples include “proper quotation marks” not "straight marks"; correct “nesting of ‘quote marks’”; correct use of dashes (use hyphen to connect run-on words, en-dash for ranges of numbers etc, such as sections 4–6, and em-dash to offset text—like this—from the main sentence (none of these are spaced); single space after period; and probably a few more. Nandiya's script at [suttacentral.net/tools](http://suttacentral.net/tools) does a great job of cleaning and correcting these things, but you need to check by hand.

* **Local usage.** Different languages use different punctuation styles for quotes and the like. Ensure that your text uses the correct style for your language. For Chinese texts we use proper monospace punctuation. Note that what you see on the web is, if it's anything like English, not always the correct style. If in doubt, consult a proper style guide for your language. If there are some special items that SuttaCentral does not currently support, let us know and we will fix it. In addition, ensure that you use the correct Unicode glyph for any special characters in your language. If any of these are absent from the fonts we use on SuttaCentral, we will work with the font designers to include them.

* **Diacritical marks.** Ensure that if your text uses any Pali terms that it has the correct diacritical marks. Do not accept substitutes, such as Velthuis with its doubled aa's. If there are no diacriticals, they should be added. If there are a lot of them, we can help. We run the file against a dictionary in your language, extract the non-native words, then add the marks, then put them back again.
