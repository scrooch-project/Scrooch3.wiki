Want to change the default project in your mod? Meet **`default.js`**, a Scrooch3 addon that lets you set any SB3 as your default! 🎉

Here’s how to use it:

1. Open `scrooch3/default.js`.
2. Replace `"https://cattymod.app/assets/default.sb3"` with the link to your own `.sb3` file. **Important:** Don’t use a Scratch URL—you need a direct `.sb3` file. You can, for example, upload it to your GitHub repo where your Scrooch 3 mod is hosted.
3. The addon also hooks the **New** button, so clicking it will open your chosen project automatically.

---

To include it in your project, add this **just above the second-to-last line** in `index.html`, `editor.html`, and `fullscreen.html`:

```html
<script src="scrooch3/default.js"></script>
```
## Fact
This addon does the exact same feature as the unsupported Scrooch 2 so there is no point of using Scrooch 2!