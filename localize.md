# Localization

Localizing content for the Primer is relatively straight forward, and involves editing content as [markdown](https://guides.github.com/features/mastering-markdown/) with some extra bits to allow for LaTeX, certain JXS tags, and special `<div className="..."> ... </div>` code.

1. fork [the project](https://github.com/Pomax/BezierInfo-2),
2. Each section directory in the `./components/sections/` directory contains a `content.en-GB.md` file which acts as master English document,
3. create a file called `content.{locale code}.md` in the same directory for your locale and language, using as fully qualified [LCID code](http://www.science.co.il/Language/Locale-codes.php) as possible (for instance, Japanese is `content.ja-JP.md`, Simplified Chinese is `content.zh-CN.md`, etc.), taking note that the initial two letter language indicated uses lowercase letters, and the second two letter locale code uses uppercase letters.
4. Translate the English content to your locale!
5. Form a PR to the Pomax/BezierInfo-2 repository for any translated files you make in this way.

## Localize the Localizer!

Don't forget to localize the localize switcher code, too, found over at [`components/localized/LocaleSwitcher/`](https://github.com/Pomax/BezierInfo-2/tree/master/components/localized/LocaleSwitcher).

Add an entry for your own `locale-LANGUAGE` code to the locales list in the `content.en-GB.md` file, as well as any other `content.{localeCode}.md` file you find in this directory, so that people will be able to switch to your reading the primer in your language. Then add your own `content.{your locale}.md` similar to how all the other content gets localized so that people can see the locale switcher in your language.

## Questions about Localizing?

Please can ask any questions relating to localization on the [github issue tracker](https://github.com/Pomax/BezierInfo-2/issues), so that there is a record of the discussion. This keeps all the information in a single, easily found, place where anyone who is interested in localizing the content can look to see if their own question(s) were already covered.

## Typographic conventions

- Don't use spaces or the like to make text "look right" - we'll use appropriate fonts and presentation CSS for each locale to take care of getting the spacing right (in cases where this is insufficient, custom per-locale JavaScript can be written to ensure moderately decent presentation until browser-supported OpenType and the CSS specifications catch up)

## Conventions for specific locales

### English

English content uses British spelling. There is an en-GB, which also acts as default locale, and there will not be an en-US. I don't see a reason to have multiple localizations for mutually intelligible versions of English. If, however, you want to help localize the content to a specific English-derived creole language, that's totally awesome and I highly encourage you to submit your PRs!

### Japanese

- no specific policies atm.

### Chinese (mainland)

- no specific policies atm.
