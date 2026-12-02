# Page 3: Mini Trivia & Secret Corner

You made it to **Page 3**! From here you can loop right back to the home page.

[← Back to Page 2](./hobbies.md) | [🏠 Back to Home (`index.md`)](./index.md)

---

## Quick CSE 29 / GitHub Pages Mini Quiz

Test your Lab 10 knowledge right here in the browser:

<div style="padding: 16px; border: 2px solid #155799; border-radius: 10px; background: #f4f9ff; margin: 16px 0;">
  <p><strong>1. Which file name does GitHub Pages look for by default as your homepage?</strong></p>
  <button onclick="checkQ1('a')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">A. home.txt</button>
  <button onclick="checkQ1('b')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">B. index.md (or index.html)</button>
  <button onclick="checkQ1('c')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">C. readme.docx</button>
  <p id="q1-result" style="font-weight: bold; margin-top: 8px;"></p>

  <p style="margin-top: 16px;"><strong>2. Which Markdown syntax embeds an image?</strong></p>
  <button onclick="checkQ2('a')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">A. ![alt](path/to/img.png)</button>
  <button onclick="checkQ2('b')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">B. [alt](path/to/img.png)</button>
  <button onclick="checkQ2('c')" style="margin: 4px; padding: 6px 12px; cursor: pointer;">C. &lt;pic src="img.png"&gt;</button>
  <p id="q2-result" style="font-weight: bold; margin-top: 8px;"></p>
</div>

<script>
function checkQ1(choice) {
  const el = document.getElementById("q1-result");
  if (choice === "b") {
    el.textContent = "✅ Correct! GitHub Pages serves index.md (rendered as index.html) by default.";
    el.style.color = "#159957";
  } else {
    el.textContent = "❌ Not quite — try again!";
    el.style.color = "#c0392b";
  }
}

function checkQ2(choice) {
  const el = document.getElementById("q2-result");
  if (choice === "a") {
    el.textContent = "✅ Spot on! Don't forget the leading exclamation mark !";
    el.style.color = "#159957";
  } else {
    el.textContent = "❌ Close! Remember images start with an exclamation mark (!).";
    el.style.color = "#c0392b";
  }
}
</script>

---

## Complete the Loop

Ready to head back to the start?

- [🏠 Return to `index.md`](./index.md)
- [🍽️ Revisit `hobbies.md`](./hobbies.md)
