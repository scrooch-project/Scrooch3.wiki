Do you want to change the default project on your mod? Introducing `default.js`, a Scrooch3 addon to set the default project to anything!
To do it, first go to the file `scrooch3/default.js` and change "https://cattymod.app/assets/default.sb3" to a sb3 link. Don't do a Scratch URL, as you need to have a real sb3 file like for example upload it to your GitHub repo where your Scrooch 3 mod is!

***

Put it in your project by adding this below the 2nd to last line on index.html, editor.html and fullscreen.html:
```html id="xsssrz"
<script src="scrooch3/default.js"></script>
```