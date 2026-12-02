# Welcome to My CSE 29 Lab 10 Site!

Hi there! This site was built for **UCSD CSE 29 — Lab 10 (GitHub Pages)** using **Markdown**, *Jekyll*, and a little bit of <u>interactive web magic</u>.

![A cozy developer desk with a laptop, coffee, and a cat](./images/desk-cat.png)

---

## Navigation Loop

Explore all three pages of this site (they form a loop!):

- **You are here:** `index.md` (Home)
- **Next stop:** [Page 2 — Icebreaker & Hobbies](./hobbies.md)
- **Final stop:** [Page 3 — Mini Trivia & Secret Corner](./secret.md)

---

## Markdown Syntax Showcase

Here is a quick tour of basic Markdown elements rendered on GitHub Pages:

### 1. Text Formatting
- **Bold text** with `**bold**`
- *Italicized text* with `*italic*`
- <u>Underlined text</u> with `<u>underlined</u>`
- ~~Strikethrough~~ with `~~strikethrough~~`
- `Inline code` with backticks

### 2. Blockquote & Code Block
> "Writing down what we've done and how we've done it forces us to confront lingering misconceptions and cements what we learned in our memories." — *CSE 29 Lab 10*

```c
#include <stdio.h>

int main(void) {
    printf("Hello from GitHub Pages!\n");
    return 0;
}
```

### 3. Lab 10 Checklist
- [x] Create a public GitHub repository
- [x] Add `index.md` and extra `.md` pages
- [x] Include a local image in `./images/`
- [x] Add links, formatting, and something fun!

### 4. Quick Reference Table

| Tool | Purpose | Link |
| :--- | :--- | :--- |
| **GitHub Pages** | Host static sites from a repo | [pages.github.com](https://pages.github.com/) |
| **Markdown Guide** | Syntax cheat sheet | [markdownguide.org](https://www.markdownguide.org/cheat-sheet/) |

---

## Something Fun: Fortune & Confetti Button

Click the button below for a random **CSE / Late-Night Coding Fortune**!

<div style="padding: 16px; border: 2px solid #159957; border-radius: 10px; background: #f6fffa; margin: 16px 0;">
  <button id="fortune-btn" onclick="drawFortune()" style="padding: 10px 18px; font-size: 16px; font-weight: bold; color: white; background: #159957; border: none; border-radius: 6px; cursor: pointer;">
    ✨ Draw a Coding Fortune
  </button>
  <p id="fortune-output" style="margin-top: 12px; font-size: 16px; color: #1b4332; font-weight: 500;">
    Click the button to reveal your fortune...
  </p>
</div>

<script>
const fortunes = [
  "🍜 Your next git push will succeed on the first try (no merge conflicts!).",
  "🐱 A mysterious cat approves of your clean Markdown formatting.",
  "⚡ Zero segfaults await you in your next C assignment!",
  "☕ Coffee + GitHub Pages = instant portfolio upgrade.",
  "🎉 You found the luckiest commit hash of the week!"
];

function drawFortune() {
  const idx = Math.floor(Math.random() * fortunes.length);
  document.getElementById("fortune-output").textContent = fortunes[idx];
}
</script>

<details>
<summary>🤫 Click to expand a hidden note</summary>
<p>You found the secret dropdown! Try visiting <a href="./hobbies.html">Page 2</a> and <a href="./secret.html">Page 3</a> to complete the loop.</p>
</details>

---

[Next Page: Icebreaker & Hobbies →](./hobbies.md)
