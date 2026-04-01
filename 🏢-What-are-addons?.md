**Addons** *(not to be confused with the TurboWarp Addons shown in the Scrooch navbar)* are a feature in **Scrooch 3** that let you apply **permanent custom modifications** to the editor.

Unlike editing `editor.js` or `player.js`, addons are:

* ✅ Easier to install
* ✅ Safer (no risk of breaking core files)
* ✅ Reusable across different Scrooch mods

---

## 📄 Example Addon

Want to see how an addon works?

👉 [[View example addon](https://github.com/scrooch-project/Scrooch3/blob/editor/scrooch3/changeButton.js)](https://github.com/scrooch-project/Scrooch3/blob/editor/scrooch3/changeButton.js)

---

## 📥 Installing an Addon

To install an addon, add a `<script>` tag to both:

* `index.html`
* `editor.html`

Place it **just above the closing `<body>` tag** (second-to-last line):

```html
<script src="scrooch3/changeButton.js"></script>
```

💡 Make sure to update the `src` to match your addon file.

---

## 🧠 How Addons Work

Addons run as separate JavaScript files that:

* Modify the editor interface
* Add new features or buttons
* Change behavior without editing core files

This makes them a powerful and flexible way to extend Scrooch.

---

## 🤝 Share Your Addon

Made your own addon? You can share it with others!

👉 Submit it here:
[https://github.com/scrooch-project/Scrooch3/issues/new/choose](https://github.com/scrooch-project/Scrooch3/issues/new/choose)

We may include it in the official docs so others can use it too 🎉
