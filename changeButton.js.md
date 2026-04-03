On Scrooch 3, next to the See Inside button is a useless PenguinMod Feedback button.
This addon for Scrooch 3 fixes this so you can customise the button to your liking!

--- 

To add this addon, follow these steps:

### 🧩 Step 1: Edit the Button Script

1. Go to your repository and open:

```id="fdtwn9"
scrooch3/changeButton.js
```

2. Find:

```js id="8bmxol"
link.href = "https://www.google.com";
```

👉 Replace with your own URL.

3. Then find:

```js id="phafw8"
span.textContent = "Google";
```

👉 Change the button text.

***

### 📄 Step 2: Enable the Script

1. Open both:
    * `index.html`
    * `editor.html`
    * `fullscreen.html`
2. Paste this under the **second-to-last line**:

```html id="xsssrz"
<script src="scrooch3/changeButton.js"></script>
```

***

### ✅ Done!

🎉 Your custom push button will now appear next to the **“See Inside”** button.

***
**Note:** _CattyMod uses a custom version of changeButton.js that changes depending if you are on the editor or not._