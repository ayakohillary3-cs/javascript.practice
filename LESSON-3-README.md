# Lesson 3: Strings

My JavaScript practice from the SuperSimpleDev course.

## What I learned

- A string is text inside quotes: `'...'`, `"..."` or backticks
- Concatenation joins strings with `+`
- `+` works left to right: `'Ksh ' + 50 + 20` gives `'Ksh 5020'`
- Template strings use `${...}` for interpolation
- Escape characters: `\'` and `\n`
- Template strings can span several lines
- Calculating money in cents avoids decimal errors
- `Math.round()` rounds to the nearest whole number

## Exercises

| File | Task |
| --- | --- |
| 03(a) | Create the string `'My name is: '` |
| 03(b) | Create my name as a string |
| 03(c) | Join the two with concatenation |
| 03(d) | Total cost using concatenation |
| 03(e) | Total cost using a template string |
| 03(f) | Show the total in a popup |
| 03(g) | Total with decimals, worked in cents |
| 03(h) | The same with a template string |
| 03(i) | Show it in a popup |
| 03(j) | Two-line popup message |
| 03(k) | Cart: number of items and their cost |
| 03(l) | Cart: shipping and handling |
| 03(m) | Cart: total before tax |
| 03(n) | Cart: estimated tax (10%) |

## Mistakes I fixed

- Putting math inside quotes, so it printed as text
- Forgetting brackets, so numbers were joined instead of added
- Leaving out `{ }` in `${...}`
