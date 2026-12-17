# Real Time Character Counter (HTML, CSS & JavaScript)

A text box that counts your characters while you type. It shows how many characters you have written and how many are left, up to a limit of 80.

🔗 **Try it live:** https://muhammaduzairkhalid15.github.io/Real-Time-Character-Counter-JavaScript-Uzi-Solutions/
💻 **Repository:** https://github.com/MuhammadUzairKhalid15/Real-Time-Character-Counter-JavaScript-Uzi-Solutions

## 🎮 How to Use

1. Click the text box and start typing.
2. Watch **Total Characters** go up and **Remaining** go down.
3. The box stops accepting text at 80 characters.
4. Delete some text and the numbers go back.

## ✨ Features

- ⌨️ Counts your characters as you type
- 🔢 Shows both **Total Characters** and **Remaining**
- 🚧 Limit of 80 characters with the `maxlength` attribute
- 🎨 Pink card on a salmon page with colored numbers
- 🚫 No libraries or frameworks

## 🔧 Built With

- **HTML5** – `textarea` with `maxlength`
- **CSS3** – flexbox, box shadow, custom colors
- **JavaScript (ES6)** – DOM selection, keyboard events, `value.length`, `getAttribute()`

## 📂 Project Structure

```
Real-Time-Character-Counter-JavaScript-Uzi-Solutions/
├── index.html
├── style.css
└── index.js
```

## 🚀 Getting Started

1. Clone the repository
   ```
   git clone https://github.com/MuhammadUzairKhalid15/Real-Time-Character-Counter-JavaScript-Uzi-Solutions.git
   ```
2. Open `index.html` in your browser and type something in the box.

## 💡 What I Practiced

- Listening to keyboard events on a `textarea`
- Reading the text length with `value.length`
- Reading an HTML attribute with `getAttribute()`
- Updating text on the page with `innerText`
- Calling a function once at the start and again on every key press

## 🔮 Ideas for Next

- Update the counter when text is pasted with the mouse
- Change the color of **Remaining** when it is almost zero
- Make the limit a setting instead of a fixed 80
- Add a word counter

## 📬 Feedback

Feedback and suggestions are always welcome. Feel free to open an issue or reach out on LinkedIn!
