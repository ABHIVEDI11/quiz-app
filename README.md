<div align="center">

<img src="./assets/images/banner.svg" alt="Awesome Quiz App banner" width="100%" />

# 🧠 Awesome Quiz App

A timed, multiple-choice quiz application built with vanilla **HTML**, **CSS**, and **JavaScript** — no frameworks, no dependencies.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg?style=flat-square)

[**🚀 Live Demo**](https://endearing-profiterole-56ae30.netlify.app/) · [Features](#-features) · [Getting Started](#%EF%B8%8F-getting-started) · [How It Works](#-how-it-works)

</div>

---

## 📖 Overview

This project is a fully interactive quiz app that runs entirely in the browser. Players read a set of rules, start the quiz, and answer 10 multiple-choice questions against a **15-second countdown timer per question**. Correct and incorrect answers are visually highlighted instantly, and a final results screen shows the player's score out of 10.

It was built as a practical exercise in **DOM manipulation**, **timers (`setInterval`)**, **event-driven UI states**, and **CSS transitions** — structured to be easy to read, extend, and reuse.

## 🚀 Live Demo

👉 **[Try it here](https://endearing-profiterole-56ae30.netlify.app/)**

You can also deploy your own copy for free with **GitHub Pages**:

1. Push this repo to GitHub
2. Go to **Settings → Pages**
3. Set the source branch to `main` and folder to `/ (root)`
4. Your quiz will be live at `https://<your-username>.github.io/<repo-name>/`

## ✨ Features

- ✅ 10 multiple-choice JavaScript-themed questions
- ⏱️ 15-second countdown timer per question, with a visual progress bar
- 🚫 Answers lock automatically once time runs out or an option is selected
- ✔️❌ Instant visual feedback — correct answers turn green with a check icon, incorrect ones turn red with a cross icon
- 📊 Live question counter (`1 of 10 Questions`)
- 🏆 Final results screen showing the player's score out of 10
- 🔁 **Replay Quiz** and **Quit Quiz** options on the results screen
- 📜 A pre-quiz rules modal explaining how the game works
- 🎨 Clean, card-style UI built with the Poppins font and Font Awesome icons
- 📱 Responsive, centered layout

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| **HTML5** | Page structure & markup |
| **CSS3** | Styling, transitions, and layout (native CSS nesting) |
| **JavaScript (ES6)** | Quiz logic, timers, DOM manipulation, event handling |
| **Font Awesome** | Icons (crown, check, cross) |
| **Google Fonts** | Poppins typeface |

No build tools, frameworks, or external JS libraries are required.

## 📂 Project Structure

```
quiz-app/
├── index.html               # Main HTML structure
├── css/
│   └── style.css            # Styling for layout, cards, and transitions
├── js/
│   ├── question.js          # Quiz question bank (text, options, answers)
│   └── script.js            # Quiz logic (timer, scoring, navigation)
├── assets/
│   └── images/
│       └── banner.svg       # README banner illustration
├── LICENSE
└── README.md
```

## ⚙️ Getting Started

No installation or build step is required — this is a static site.

### Option 1: Open directly
1. Clone or download this repository
   ```bash
   git clone https://github.com/<your-username>/<repo-name>.git
   ```
2. Open `index.html` in your browser

### Option 2: Run with a local server (recommended)
```bash
# Using Python 3
python3 -m http.server 8000

# Then visit
http://localhost:8000
```

Or use the **Live Server** extension in VS Code.

## 🕹️ How to Play

1. Click **Start Quiz** to view the rules
2. Click **Continue** to begin — the first question appears with a 15-second timer
3. Select an answer before time runs out
   - Your choice is locked in immediately, and the correct answer is revealed
   - If time runs out before you answer, the correct answer is shown automatically
4. Click **Next Que** to move to the next question
5. After the 10th question, your final score is displayed
6. Choose **Replay Quiz** to try again, or **Quit Quiz** to exit

## 🧠 How It Works

- `question.js` stores the quiz bank as an array of objects — each with a question, an answer, and a list of options
- `script.js` renders the current question and its options into the DOM via `showQuestion()`
- `handleTiming()` runs a `setInterval` countdown; when it hits zero, the correct answer is highlighted automatically and the **Next** button activates
- `handleProgressBar()` animates a progress bar in sync with the countdown
- `optionClickHandler()` checks the selected answer against the correct one, updates the score, and applies `correct`/`incorrect` styling with icons
- `handleShowResults()` displays the final score once all 10 questions are completed

## 🔮 Possible Enhancements

Ideas for extending this project further:

- [ ] Question categories or difficulty levels
- [ ] Shuffle questions/options on each playthrough
- [ ] Persist high scores using `localStorage`
- [ ] Sound effects for correct/incorrect answers
- [ ] Light/dark theme toggle
- [ ] Loading questions dynamically from an external API

Contributions and pull requests for any of the above are welcome!

## 🤝 Contributing

Contributions are welcome! To contribute:

1. Fork this repository
2. Create a new branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m "Add your feature"`)
4. Push to your branch (`git push origin feature/your-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<div align="center">

⭐ If you found this project helpful, consider giving it a star on GitHub!

</div>
