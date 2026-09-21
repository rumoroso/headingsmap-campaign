# HeadingsMap remote campaign file

`campaign.json` in this folder is fetched periodically by the HeadingsMap
extension's background script and cached. It controls the small dismissible
banners shown in the panel footer and inside the Contribute dialog, without
needing a new extension release.

It must always be valid JSON — no comments allowed there, which is why this
file exists as the reference instead. The shape mirrors the local fallback
campaigns defined in `content_scripts/customContentService.js` in the
`headingsmap` repo, minus the `render` function option (JSON can't carry
code — only the `content` node tree below is available here).

Everything about how a campaign looks — its markup and its CSS — lives in
this file. The extension itself knows nothing about any particular campaign's
design; it only knows the lifecycle fields (`target`, scheduling, dismiss)
and a small, fixed, safe way to turn a `content` tree into real elements.

## Shape

```json
{
  "campaigns": [
    {
      "id": "example-campaign",
      "target": "panelFooter",
      "enabled": true,
      "startDate": null,
      "endDate": null,
      "dismissible": true,
      "dismissMode": "forever",
      "cooldownDays": 30,
      "override": false,
      "content": {
        "tag": "span",
        "class": "row",
        "children": [
          {"tag": "span", "class": "text", "text": "Some announcement text."},
          {"tag": "a", "class": "link", "text": "Learn more", "href": "https://example.com"}
        ]
      },
      "css": ".row { display: inline-flex; align-items: center; } .link { font-weight: 700; text-decoration: underline; }"
    }
  ]
}
```

## Lifecycle fields

| Field | Meaning |
| --- | --- |
| `id` | Unique string. Dismissal is tracked per id — reusing an id means a user who already dismissed it under this id won't see it again. Use a new id for a genuinely new/different campaign; keep the same id only for minor edits to the same one. |
| `target` | Which slot it renders into. Currently `panelFooter` (bottom of the results panel) or `contributeDialog` (inside the Contribute dialog). |
| `enabled` | `true`/`false`. Lets you stage a campaign in the file without deleting it — set to `false` to hide it without removing the entry. Defaults to `true` if omitted. |
| `startDate` | ISO date string (e.g. `"2026-09-01"`) or `null`. Campaign is withheld before this date. |
| `endDate` | ISO date string or `null`. Campaign stops showing after this date, dismissed or not. |
| `dismissible` | `true`/`false`. Whether the × close button appears. Defaults to `true`. The close button is always rendered by the extension itself, outside anything this file controls — no campaign CSS can hide or restyle it. |
| `dismissMode` | `"forever"` or `"cooldown"`. `forever`: once dismissed, never shows again (same id). `cooldown`: reappears after `cooldownDays` days. |
| `cooldownDays` | Number of days before a dismissed `cooldown` campaign reappears. Only used when `dismissMode` is `"cooldown"`. |
| `override` | `true`/`false`. When `true`, ignores dismiss state entirely — always shows again next time, even if dismissed. The × still closes it for that one viewing. Use sparingly, for things that genuinely need to reach everyone. Defaults to `false`. |

## `content` — the markup tree

`content` is a tree of plain nodes, each shaped like:

| Key | Meaning |
| --- | --- |
| `tag` | Required. One of `span`, `div`, `p`, `a`, `strong`, `em`, `b`, `i`, `br`. Anything else makes that node (and its subtree) simply not render. Nothing that can script, embed, or navigate on its own is available. |
| `class` | Optional. A class name (or space-separated names) for `css` below to hook into. Any string is accepted as-is — it only ever becomes an element's `class` attribute, never parsed or executed. |
| `text` | Optional. Plain text content, always inserted as a real text node — never parsed as HTML, so `<`, `>`, `&` etc. show up literally rather than being interpreted. Either a plain string, or a per-language object (see below). |
| `ariaHidden` | Optional. `true` sets `aria-hidden="true"` — use for a purely decorative node (an icon glyph, say) that has no meaning of its own to announce. |
| `ariaLabel` | Optional. A non-empty string sets `aria-label` on the node — use when the visible text alone wouldn't make sense read out of context (e.g. a link whose text is just "explore"). Either a plain string, or a per-language object (see below). |
| `href` | Only meaningful on `tag: "a"`. Must start with `http://` or `https://` — anything else (`javascript:`, `data:`, a bare path, ...) is silently dropped, so the link just won't have an `href`. The extension always adds `target="_blank" rel="noopener"` itself; you cannot change or remove that. |
| `children` | Optional array of nodes, same shape, nested as deep as needed. |

There is no generic "attributes" bag and no `style` attribute — those are deliberately not supported, so a campaign can never carry an event handler (`onclick`, ...) or inline script. Text, structure, and links are the only things a node can express; all actual appearance goes through `css`.

## Translating `text` and `ariaLabel`

Both fields accept either a plain string (shown to everyone, regardless of
language) or an object mapping a language code to the string for that
language:

```json
{"tag": "span", "class": "text", "text": {"en": "Beyond headings ·", "es": "Más allá de los encabezados ·"}}
```

At render time the extension picks the entry for its **current UI
language** — the same language the rest of the extension's own text is
in (set in the extension's settings, English by default). If that
language isn't present in the object, it falls back to `"en"`. If `"en"`
is also missing, the node renders with no text at all, so always include
an `"en"` entry.

Supported language codes match the extension's own locales:
`en`, `es`, `fr`, `pl`, `ja`, `sk`. You don't have to translate into all
of them — provide whichever you have; anything missing just falls back to
English. A plain string (no object) is the same as providing only `"en"`.

Because the language is read once per panel build, a banner already on
screen won't retranslate itself if someone changes the language setting
mid-session — same as every other piece of translated text in the
extension, changing the language takes effect after the extension is
closed and reopened.

Brand names or proper nouns you don't want translated (e.g. "surea11y")
should just be a plain string, not part of the translated object.

## `css` — this campaign's own styling

`css` is a plain string of CSS rules. The extension renders this campaign's
`content` tree inside its own isolated shadow root and injects this CSS
*inside that same shadow root* — so:

- Selectors in `css` only ever match elements inside this campaign's own
  `content` tree. They cannot reach anything else in the panel, and they
  cannot reach the campaign's own dismiss button (it lives outside this
  shadow root on purpose).
- To react to the extension's dark theme, use `:host([data-theme="dark"])` as
  a prefix — the extension sets that attribute on the shadow host itself when
  dark mode is active. Plain `.dark-theme ancestor-selector` (as used
  elsewhere in the extension's own CSS) does **not** work here, since
  `.dark-theme` lives outside this shadow root.
- Anything not overridden here has no built-in default anymore — the
  extension ships no color, size, or spacing for any campaign-specific class.
  If `css` is left out entirely, the content still renders, just unstyled
  (inheriting only ambient properties like font size/family from the panel).

## Worked example (not currently active)

This is the "Beyond headings · explore core" banner design — kept here as a
concrete reference, not inside the live `campaigns` array above:

```json
{
  "id": "surea11y-core",
  "target": "panelFooter",
  "dismissible": true,
  "dismissMode": "cooldown",
  "cooldownDays": 30,
  "content": {
    "tag": "span",
    "class": "row",
    "children": [
      {
        "tag": "span",
        "class": "tag",
        "children": [
          {"tag": "span", "class": "tile", "ariaHidden": true, "text": "✓"},
          {
            "tag": "span",
            "class": "word",
            "children": [
              {"tag": "span", "class": "before", "text": "sure"},
              {"tag": "span", "class": "after", "text": "a11y"}
            ]
          }
        ]
      },
      {"tag": "span", "class": "text", "text": {"en": "Beyond headings ·", "es": "Más allá de los encabezados ·"}},
      {"tag": "a", "class": "link", "text": {"en": "explore core", "es": "explora el núcleo"}, "href": "https://surea11y.dev"}
    ]
  },
  "css": ".row { display: inline-flex; align-items: center; } .tag { display: inline-flex; align-items: stretch; height: 20px; margin-right: 6px; border-radius: 3px; overflow: hidden; line-height: 1; vertical-align: middle; } .tile { display: inline-flex; align-items: center; justify-content: center; width: 20px; font-size: 11px; color: #FFF; background-color: #0B6E4C; } :host([data-theme=\"dark\"]) .tile { color: #04150E; background-color: #3BC98F; } .word { display: inline-flex; align-items: center; padding: 0 6px; font-size: 13px; border: 1px solid #B9BFB8; border-left: none; border-radius: 0 3px 3px 0; color: #4E5651; } :host([data-theme=\"dark\"]) .word { border-color: #3A4441; color: #F7F8F6; } .after { font-weight: 700; color: #0B6E4C; } :host([data-theme=\"dark\"]) .after { color: #3BC98F; } .text { color: #5F6660; margin-left: 6px; } :host([data-theme=\"dark\"]) .text { color: #9BA69F; } .link { font-weight: 700; color: #0B6E4C; text-decoration: underline; margin-left: 4px; } .link:hover, .link:focus-visible { color: color-mix(in srgb, #0B6E4C 86%, #000); } :host([data-theme=\"dark\"]) .link { color: #3BC98F; } :host([data-theme=\"dark\"]) .link:hover, :host([data-theme=\"dark\"]) .link:focus-visible { color: color-mix(in srgb, #3BC98F 86%, #fff); }"
}
```

To go live with it, copy this object into the `campaigns` array in
`campaign.json`.

## Turning everything off

```json
{"campaigns": []}
```

This must stay a valid JSON object with `campaigns` as an (empty) array. An
unreachable URL, invalid JSON, or a response missing `campaigns` entirely is
treated as a **failed fetch**, not as "off" — the extension keeps whatever it
last successfully cached (or its own local fallback banners, if it has never
fetched successfully) instead of going quiet. An explicit `{"campaigns": []}`
is the only way to actually show nothing everywhere.

## Partial coverage

If `campaigns` doesn't include any entry for a given `target`, that slot shows
nothing — it does **not** fall back to the extension's local default banner
for that slot. Only a genuinely failed fetch falls back to local defaults.
