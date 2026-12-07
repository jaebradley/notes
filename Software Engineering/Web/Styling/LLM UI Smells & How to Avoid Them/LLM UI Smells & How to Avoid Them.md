# [LLM UI Smells & How to Avoid Them](https://gist.github.com/birep/bb865b2799d3f86d55fde62d7911afbb)
* > If an element does not help a user understand what the tool does, where they are, or what action to take next, it is visual noise.
* > an LLM's visual choices converge on the statistical average of every generic Tailwind/Dribbble/tutorial page scraped between 2019 and 2024: purple gradients, rounded cards, Inter font, 3-column feature grids.
* > If the header alone (Project Settings) communicates what the section is, you don't need // 02 — CONFIGURATION MODULE.
* > Badges are for exceptional state changes (e.g., DISCONNECTED, ERROR, SYNCING (3 items left)). If a state is normal and perpetual, do not display a badge. Never animate a badge unless it represents an in-flight background process.
* > Use high-contrast neutrals with a single, deliberate, brand-specific accent color. Never use a gradient where a flat, confident solid color works better.
* > Ban emojis in UI controls and headings entirely. If an action or navigation item needs an icon, use a consistent, single-weight icon set (e.g., Lucide, Phosphor, Heroicons) and ensure the icon adds clarity, not just color.

```
The Smell: In an attempt to avoid generic Tailwind purple, the LLM over-corrects to a predictable "indie-hacker aesthetic":
- Background: Warm oatmeal / cream paper (#FBF9F5)
- Typography: High-contrast editorial serif (Fraunces, Playfair, Cormorant) paired with JetBrains Mono
- Accents: Terracotta, clay, or sage green
- Decorative double slashes (//) on tech headings
Why it happens: The counter-trend to slop has itself become a statistical average.
The Fix: Match the design language to the actual medium and problem domain. An enterprise inventory tracker shouldn't look like a 19th-century apothecary catalogue.
```

## [HackerNews Discussion](https://news.ycombinator.com/item?id=50783703)
* > [The modern interpretation of UX does seem to be that 'We must give the User an Experience (that they will remember)', while to me the ideal UX is the opposite: a User must rarely Experience anything. If I'm consciously experiencing the interface, it's probably in the way.](https://news.ycombinator.com/item?id=50784052)
