# Design notes: Catch-22 review

The look comes from the book cover: flat blue paper, torn white edges, block-shadow letters and the red cut-out man.

## Color
| Name | Value | Used for |
| --- | --- | --- |
| blue | `#0c72b8` | Top bar, title area, quote, verdict, plus signs |
| red | `#e0291e` | Spoiler warning, the man, rating bombs, verdict tag, minus signs |
| white | `#ffffff` | Page background, text on blue |
| ink | `#17181a` | Text, letter shadows, footer |
| ink-soft | `#4d5156` | Labels in the book details |
| silver | `#d5d8db` | Footer text |

## Type
- Headings: Protest Strike, the closest free match to the cover lettering. Upright, one weight.
- Body: Literata, 18px, lines no wider than 37rem.
- The block shadow (`--block`) is only for the title, the spoiler warning and the verdict heading.

## Shape
- Colored areas are strips of torn paper (`.torn`). No rounded cards, gradients or outlined boxes.
- The only soft shadows are under the book cover and the tag stuck to it.

## Motion
- Everything moves in `steps()`, like stop-motion paper cut-outs. No fades or smooth slides as sections appear.
- Each animation plays once. The falling man and the mission counter follow the scroll.
- With "reduce motion" turned on, everything is simply shown in place.
