# 🚧 Work In Progress 🚧


# Firefox Styles Snippets (via userChrome.css)

> Note: Starting with Firefox 69 you have to enable toolkit.legacyUserProfileCustomizations.stylesheets in about:config.

In 'Profile Directory' `(Menu > Help > Troubleshooting Information > Profile Directory)`
create folder `chrome` with file `userChrome.css`.

To find and inspect browser's selectors open [Browser Toolbox](https://developer.mozilla.org/en-US/docs/Tools/Browser_Toolbox).

---

### Completely hide tabs strip
<ul>

```css
#TabsToolbar {
  display: none;
}
```
</ul>

### Hide tabs strip only in fullscreen
<ul>

```css
#TabsToolbar[inFullscreen="true"] {
  display: none;
}
```
</ul>

### Hide sidebar top-menu
<ul>

```css
#sidebar-header {
  display: none;
}
```
</ul>
