# Actual Midnight (built-in)

This folder mirrors the built-in **Midnight** theme as a catalog-installable custom theme. Publish the contents as GitHub repo **`actualbudget/midnight-theme`** with `actual.css` at the repository root.

## `customThemeCatalog.json`

After the repo exists and `actual.css` is on the default branch, add an entry to the themes array in `packages/desktop-client/src/data/customThemeCatalog.json`.

Place the three official themes (**Actual Dark**, **Actual Light**, **Actual Midnight**) at the **top** of the array, in **alphabetical order by `name`** (so they sort ahead of community themes and stay grouped).

Use this object for **Actual Midnight**:

```json
{
  "name": "Actual Midnight",
  "repo": "actualbudget/midnight-theme",
  "colors": [
    "#373b4a",
    "#080811",
    "#e8ecf0",
    "#a368fc",
    "#a368fc",
    "#141520"
  ],
  "mode": "dark"
}
```

The `colors` array is six representative hex values from this theme (page background, sidebar, primary text, primary button, link, table surface).

See the sibling `light-theme` and `dark-theme` folders for their catalog objects.
