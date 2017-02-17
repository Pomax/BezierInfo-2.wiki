# Localization

Localizing content for the Primer is relatively straight forward, and involves editing content as [markdown]() with some extra bits to allow for LaTeX, certain JXS tags, and special `<div className="..."> ... </div>` code.

1. fork the project
2. Each section directory in the `./components/sections/` directory contains a `content.en-GB.md` file which acts as master English document
3. create a file called `content.{locale code}.md` in the same directory (for instance, Japanese is `content.ja-JP.md`, Chinese is `content.zh-CN.md`, etc.)
4. Translate the English content to your locale
5. Form a PR to the Pomax/BezierInfo-2 repository for any translated files you make in this way.

## Typographic conventions

- Don't use spaces or the like to make text "look right" - we'll use appropriate fonts and presentation CSS for each locale to take care of getting the spacing right (in cases where this is insufficient, custom per-locale JavaScript can be written to ensure moderately decent presentation until browser-supported OpenType and the CSS specifications catch up)

## Conventions for specific locales

### English

English content uses British spelling. There is an en-GB; there will not be an en-US.

### Japanese

- no specific policies (yet)

### Chinese (traditional)

- no specific policies (yet)

### Chinese (simplified)

- no specific policies (yet)
