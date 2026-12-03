# Foodify – Static Food Website

A 5-page food website made with **HTML and CSS only** for a web design course.
No backend, no database, no frameworks and no JavaScript.

## How to open it
Double-click `index.html` (or use the "Live Server" extension in VS Code).
All photos and icons are stored inside the `images/` folder, so they work offline.
Only the Google Fonts and the Google Map need an internet connection
(without it, the site still works with backup fonts).

## Pages
| Page | What is on it |
|---|---|
| `index.html` | Hero section, local restaurant cards, recipe teaser, about strip |
| `restaurants.html` | 3 restaurant cards + the full menu with category filter and dish pop-ups |
| `recipes.html` | 3 recipe cards with Ingredients / Steps accordions, chef's tip |
| `about.html` | Our story and values (image + text split layouts), 4 team cards |
| `contact.html` | Contact form with HTML5 validation, opening hours table, Google Map |

## Folder structure
```
foodify/
  index.html, restaurants.html, recipes.html, about.html, contact.html
  css/style.css          one stylesheet for all pages (commented by section)
  images/photoshop/      photos (.jpg)
  images/illustrator/    logo and icons (.svg)
  README.md
```

## Interactive parts without JavaScript
| Feature | Technique |
|---|---|
| Menu category filter | Hidden radio buttons + `<label>` buttons. CSS rule `#cat-mains:checked ~ .menu-grid .food-card:not(.mains) { display: none; }` |
| Dish details pop-up | Link to `#dish-pasta` + CSS `.modal:target { display: flex; }` |
| Recipe accordion | Built-in HTML `<details>` and `<summary>` elements |
| Contact form validation | HTML5 attributes: `required`, `type="email"`, `minlength`, `pattern`. Red borders use `:user-invalid` |
| Form success message | Form `action="contact.html#form-sent"`, so the success box becomes the `:target` and is shown |
| Hover effects | CSS `transition` + `transform` on cards, buttons and nav |

## Responsive design
The CSS uses grid and flexbox, with media queries at **900px**, **760px** and **520px**.
For example, the menu grid has 3 columns on desktop, 2 on tablets and 1 on phones.

## Asset checklist
Every file below **already exists**, so the site is complete:
- **Photos** are free stock photos from [Unsplash](https://unsplash.com/license) (free to use, no permission needed), already cropped to the exact size.
- **Icons** are simple SVGs drawn for this project.

**To use your own versions:** open the file in Photoshop or Illustrator, edit or redraw it,
and export it with the **same file name and size** into the same folder.
It then appears on the website automatically, with no HTML changes needed.

### Photoshop (photos → export as JPG, quality ~70–80, sRGB)
| File name | Used on | Size (px) | Format | Design tips |
|---|---|---|---|---|
| `restaurant-green-table.jpg` | restaurants (+ home cards) | 600 × 400 | JPG | Bright interior, plants, wood; warm daylight |
| `restaurant-little-noodle.jpg` | restaurants (+ home cards) | 600 × 400 | JPG | Cozy counter / noodle bar, warm lights |
| `restaurant-sunday-social.jpg` | restaurants (+ home cards) | 600 × 400 | JPG | Terrace or grill, string lights, evening mood |
| `dish-bruschetta.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Close-up from 45°, red tomatoes vs green basil |
| `dish-soup.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Top-down bowl, cream swirl, bread on the side |
| `dish-pasta.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Twirled spaghetti, add steam, boost reds slightly |
| `dish-salmon.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Grill marks visible, lemon slice for color |
| `dish-tiramisu.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Side view to show layers, cocoa dust |
| `dish-lava-cake.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Cut open with chocolate flowing, dark background |
| `drink-lemonade.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Glass with ice and mint, light background |
| `drink-iced-tea.jpg` | restaurants (card + pop-up) | 600 × 400 | JPG | Tall glass, peach slices, condensation drops |
| `recipe-pasta.jpg` | recipes | 600 × 400 | JPG | Homemade look, bowl on a kitchen towel |
| `recipe-bowl.jpg` | recipes | 600 × 400 | JPG | Top-down, colorful ingredients arranged in sections |
| `recipe-tiramisu.jpg` | recipes | 600 × 400 | JPG | Glass dish with one portion scooped out |
| `about-story.jpg` | about | 800 × 600 | JPG | People cooking together, warm and friendly |
| `about-kitchen.jpg` | about | 800 × 600 | JPG | Chef plating food, shallow depth of field |
| `team-1.jpg` … `team-4.jpg` | about | 400 × 400 | JPG | Square crop, face centered (shown as a circle), same background for all 4 |
| `home-hero.jpg` | home | 1100 × 1100 | JPG | Big colorful bowl, food centered (the corners get cropped by the rounded shape) |
| `home-recipe.jpg` | home | 1000 × 700 | JPG | Top-down plated meal on a light background |

### Illustrator (vectors → File › Export › Export As › SVG)
| File name | Used on | Size (px) | Format | Design tips |
|---|---|---|---|---|
| `icon-chef-hat.svg` | recipes (chef's tip) | 96 × 96 | SVG | Simple chef hat, white or cream lines (sits on dark green) |
| `icon-leaf.svg` | about (values) | 56 × 56 | SVG | Leaf, green `#245c3b` on light `#e8efe5` rounded square |
| `icon-pin.svg` | about (values) | 56 × 56 | SVG | Map pin, same style as the leaf |
| `icon-heart.svg` | about (values) | 56 × 56 | SVG | Heart, orange `#f27b3d` accent, same style |
| `favicon.svg` | browser tab (all pages) | 32 × 32 | SVG | Orange rounded square with a white italic "f", same as the logo mark |
| `logo.svg` *(optional, not created yet)* | header + footer | 160 × 48 | SVG | Fork + leaf icon with "foodify" text, 2 colors (green + orange). Right now the logo is made with CSS (the orange "f" square), so this is only needed if you want an image logo |

**Tips for all icons:** use the same stroke width (about 2px) and rounded corners on every icon,
use at most 2 colors from the site palette, and select "Responsive" when exporting the SVG.

## Color palette (CSS variables in `css/style.css`)
| Variable | Color | Use |
|---|---|---|
| `--green` | `#245c3b` | Buttons, labels |
| `--green-dark` | `#193f2b` | Headings, dark sections |
| `--green-soft` | `#e8efe5` | Light backgrounds, active nav |
| `--orange` | `#f27b3d` | Accents, price badges |
| `--ink` | `#26332a` | Main text |
| `--muted` | `#5f665f` | Secondary text |
| `--cream` | `#fbfaf5` | Page background |

## Accessibility
- One `<h1>` per page and headings in order (h1 → h2 → h3)
- Every image has descriptive `alt` text; every form field has a `<label>`
- The current page is marked with `aria-current="page"` in the nav
- Keyboard focus is visible on links, filter buttons and form fields
- Animations are reduced for users who choose "reduce motion" in their system settings
