# One Dark Transparent — color palette

Zed themes accept **hex only** (`#rgb`/`#rgba`/`#rrggbb`/`#rrggbbaa`) and have **no**
named-color / variable mechanism, so colors are inlined as hex in the theme JSON.
This file is the source-of-truth legend.

## Base palette (Atom One Dark)

| name | hex |
|---|---|
| background | `#282c34` |
| background highlight | `#2c313a` |
| selection | `#3e4451` |
| comment / muted | `#5c6370` |
| foreground | `#abb2bf` |
| red | `#e06c75` |
| orange | `#d19a66` |
| yellow | `#e5c07b` |
| green | `#98c379` |
| cyan | `#56b6c2` |
| blue | `#61afef` |
| purple | `#c678dd` |

## Syntax

| element | hex | notes |
|---|---|---|
| keyword | `#c678dd` | control, declaration, import |
| function / method | `#61afef` | |
| type / class | `#e5c07b` | |
| constant / boolean | `#d19a66` | |
| string | `#98c379` | |
| string escape / regex | `#56b6c2` | |
| number | `#d19a66` | |
| operator | `#56b6c2` | |
| comment | `#5c6370` italic | |
| property / member | `#e06c75` | |
| variable | `#abb2bf` | |
| variable.parameter | `#abb2bf` italic | |
| tag (html) | `#e06c75` | |
| title | `#e06c75` bold | markdown |

## Transparency

Window tint `#282c3499` (`background`, `status_bar`, `title_bar`); editor/panels/tab-bar
transparent `#00000000`; menus/popovers solid `#282c34`; borders `#00000000`.
Driven by `background.appearance: "blurred"`.
