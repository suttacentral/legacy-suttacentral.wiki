As the number of languages used on SuttaCentral has proliferated (in a good way!), font management has necessarily became more complicated.

## Font Files

Font files should be stored under `static/fonts/free` and `static/fonts/nonfree`, with the nonfree fonts being those SuttaCentral has paid to use exclusively on suttacentral.net.

Fonts should be in the `ttf` format with the extension `.ttf`, this is due to practical considerations as nearly all font tools use `ttf` as their input format. We distribute fonts to browsers in `woff` and `woff2`, but the conversion is applied automatically.

Fonts should be named along the following scheme which is based on Google font names:
```
SkolarSuttaWeb-Regular.ttf
SkolarSuttaWeb-Bold.tff
SkolarSuttaWeb-Italic.ttf
```

The main important principle is that a hyphen should only be used to separate the font style/weight from the name. Valid font styles and weights are based on CSS standards and are: `normal, bold, bolder, lighter, italic, oblique`, along with combinations like `bolditalic`, anything else including 'Regular' is silently ignored.

Please note: `smallcaps` is not a font style or weight, technically it is a font variant. Due to poor handling of font variants, presently we use a different font family for smallcaps, hence smallcaps is a part of the font name, for instance: `SkolarSuttaWebSmallcaps-Regular.ttf`.

Please also note: `smallcaps` should be spelled out in full. The abbreviation `sc` crops up too frequently.

### Using Fonts in CSS

Refer to the file `templates/css/fonts.scss` (also symlinked from `static/css/fonts/fonts.scss`), at the top of this file is a list of font family names which relate to locally hosted font files. These names are the names to be used in CSS font-family declarations. They must be reconcilable with the file names (that is, `Gentium Basic` can be reconciled with `GentiumBasic`, spaces, underscores and capitalization are all ignored).

This list of font family names in `fonts.scss` ultimately determines the `@font-face` declarations which are generated. For example `Skolar Sutta Web` appears in the list, the server will examine the font files available with that name, and generate a `@font-face` declaration for normal, bold, and italic.

**Fonts which are not locally hosted, should not appear in this list.** Instead, these should have manual @font-face entries created in the same file.

## Font Schemes

The idea of a font scheme is the broad meta-family of a font to be used for a language. The latin-based languages use the Skolar font.

At time of writing schemes are only applicable to the rendering of texts, and are not applicable to rendering of the UI components nor division pages and such.

The simple rule is that whenever a font-family, font-style, font-weight or other property intimately bound to font such as letter-spacing is used, the rule should be made in the context of a font scheme, the rule then only applies within that scheme, and there is no need to override it for languages which fall under a different scheme.

A scheme is simply a class, for instance `<main class="skolar">`, the use of a scheme implies `#text` or `.sutta` so there is generally no need to include such a selector.

All scheme specific rules should appear in `static/css/fonts/languages.scss`

> Why Font Schemes?
Font Schemes provide a way to compartmentalize CSS rules. The `Skolar` font is well developed, with bold, italic and smallcaps variants, this makes it typographically ethical to use bold, italic and smallcaps when using Skolar.
>
However for other languages, we may lack quality bold weight or italic style. Also some languages simply do not have capitalization, hence we use bold for headings.
>
The idea of the font scheme is that these rules can be applied only where applicable, obviating the need to have a second rule to override the first rule. An example is that in latin texts, we render 'Evaṁ me sutaṁ' or 'Thus have I heard' in smallcaps. If we were to simply have a rule:
```
.evam {font-family: 'Sutta Skolar Web Smallcaps'; letter-spacing: 0.02em;}
```
When it comes to rendering that in say, pi-Thai, which Skolar cannot render, the above rule will break things, and we end up having to declare a rule like:
```
.evam:lang(th), .evam:lang(pi-Thai) {font-family: inherit; letter-spacing: inherit}
```
And we also need to declare this for every single language it's not applicable for, and every time we add a language which doesn't use Skolar, we need to add that language to every override rule. Which means not only must all selectors be duplicated but the overrides end up massively outweighing the original in terms of selector length.
>
Under the DRY (don't repeat yourself) principle it should not be necessary to enter the same rule twice.
>
So the idea of font schemes in a nutshell, is to allow declaring a rule which applies only where applicable, thus eliminating a great mass of overrides.

### Font Mapping

To ensure that font schemes are applied correctly, it is handled by python code which injects the font scheme into the page template. Python needs to be informed which font scheme a language uses (technically, it could guess this by examining codepoints available in fonts and choosing the font most specific to that language! But guessing is bad).

This is defined in `static/fonts/font-schema.json`, at time of writing it looked like this:
```json
{
    "schemes": {
        "skolar": ["*"],
        "noto": ["he", "jp", "si", "pi-Sinh", "my", "pi-Mymr"],
        "lumen": ["th", "pi-Thai"]
    },
    "subsetting": {
        "KoPubBatang": ["ko"]
    }
}
```

**Schemes:** Under skolar, the `*` means it is the default choice. So all languages use the skolar scheme, unless they explicitly use another scheme.  
And for instance, <b>Si</b>nhalese uses the noto scheme.  
Schemes are not hardcoded, the scheme simply becomes a HTML class on the <main> element and can be referenced in CSS, however please keep language specific rules to `static/css/fonts/languages.scss`.

**Subsetting:** A font can be subsetted, the syntax is the font name, followed by the list of languages the font is required to render. Most the time subsetting wont be very useful because the majority of glyphs will be used in any text of significant length, but in particular cases gains can be incredible, for example Korean fonts tend to contain the entire CJK range, but hardly any of the CJ appears in Korean texts.

## Quick Reference:

Adding a new font requires four basic steps:

- Add the font file(s) to `static/fonts/[non]free` following a `FontFamilyName-Weight` naming convention, with the `ttf` format.
- Edit `/static/fonts/font-schema.json` and add the language under the appropriate scheme.
- Edit `/static/css/fonts.scss` and add the font family to the list near the top of the file.
- Edit `/static/css/languages.scss` and add the specific rule or rules to the relevant scheme so that the language will be used.

The server will automagically take care of generating WOFF and WOFF2 variants, subsetting, giving them cache-busting names, and create the `@font-face` declarations which refer to those cache-busting names.