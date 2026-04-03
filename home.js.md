**home.js** lets you add a icon at the very left of the navbar, such as a home button by default. To use this, just go to the file (scrooch3/home.js) and then find `https://cattymod.app` and then replace the link (this is where the button goes to when clicked). Then replace `https://cattymod.app/assets/home.png` with the icon you want, or keep it for a home icon. By default, the icon will be made fully white unless you remove `icon.style.filter = 'brightness(0) invert(1)';`
***

Put it in your project by adding this below the 2nd to last line on index.html, editor.html and fullscreen.html:
```html id="xsssrz"
<script src="scrooch3/home.js"></script>
```