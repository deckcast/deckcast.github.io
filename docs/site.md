# How the website works

GitHub Pages builds the website with Jekyll when a change goes to the `main` branch. No other build is necessary.

## Files

| File or folder | Contents |
| --- | --- |
| `_programs/<name>.md` | The facts of one program. The start page and the page of the program read this file |
| `_layouts/default.html` | The header and the footer of all pages |
| `_layouts/program.html` | The page of a program |
| `_includes/picture.html` | A picture with a version for dark mode and a version for light mode |
| `_includes/screenshot.html` | The screenshot of a program |
| `index.html` | The start page |
| `assets/css/site.css` | The styles |
| `assets/marks`, `assets/icons`, `assets/brand` | Copies of files from [deckcast/brand](https://github.com/deckcast/brand) |
| `assets/fonts` | Archivo, with its licence. It has the Latin letters only |
| `assets/images` | The screenshots, 1600 px wide, in WebP format |

## Change the facts of a program

Edit `_programs/<name>.md`. When a program gets a new feature or its first release, change these fields in the same week:

| Field | Contents |
| --- | --- |
| `order` | The position in the lists. It agrees with the tagline |
| `verb` | The word of the tagline. A program without a verb is not in the large list of the start page |
| `summary` | One line for the lists |
| `state` | `In design`, `In development`, `Build from source`, `Test builds` or `First test version` |
| `lead` | One or two sentences at the top of the page |
| `does` | What the program does today. A program without this field is not in "What you can try today" |
| `note` | What a person must know before they start |
| `planned` | What comes next |
| `action` | The label and the address of the button |
| `links` | More pages to read |
| `shot`, `alt` | The name of the screenshot and its description. `one: true` uses one picture for dark and light mode |

Write only what is on the `main` branch of the program in `does`.

## Change a screenshot

1. Take the pictures from `docs/images` of the program, one dark and one light.
2. Convert them: `convert main-window-dark.png -resize 1600x -quality 84 assets/images/dub-dark.webp`.

## See the website on your computer

1. Install Ruby 3 and Bundler.
2. Run `bundle install`.
3. Run `bundle exec jekyll serve`, then open `http://localhost:4000`.
