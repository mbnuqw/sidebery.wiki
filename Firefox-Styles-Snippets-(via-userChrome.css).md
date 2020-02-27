# 🚧 Work In Progress 🚧


# Firefox Styles Snippets (via userChrome.css)

> Note: Starting with Firefox 69 you have to enable toolkit.legacyUserProfileCustomizations.stylesheets in about:config.

In 'Profile Directory' `(Menu > Help > Troubleshooting Information > Profile Directory)`
create folder `chrome` with file `userChrome.css`.

To find and inspect browser's selectors open [Browser Toolbox](https://developer.mozilla.org/en-US/docs/Tools/Browser_Toolbox).

---

__Completely hide tabs strip__  
```css
#TabsToolbar {
  display: none;
}
```

__Hide tabs strip only in fullscreen__  
```css
#TabsToolbar[inFullscreen="true"] {
  display: none;
}
```

__Hide sidebar top-menu__  
```css
#sidebar-header {
  display: none;
}
```
