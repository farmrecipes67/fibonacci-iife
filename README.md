# 🔢✨ fibonacci-iife

### *Fibonacci, but make it ✨immediately invoked✨*

> A clean Fibonacci function implemented as a **Node.js IIFE** (Immediately Invoked Function Expression) — because why wait to call a function when you can just *let it cook* the moment it drops? 🍳

---

## 🤔 Vibe Check — What Is This?

You know the Fibonacci sequence — that iconic `0, 1, 1, 2, 3, 5, 8, 13...` pattern that shows up literally everywhere from sunflowers to stock charts? Yeah, this repo implements that classic algorithm, but wrapped in an **IIFE** so it runs on sight. No cap.

An IIFE (Immediately Invoked Function Expression) is a JavaScript pattern where a function executes right after it's defined — no manual function call needed. It's giving *self-starter energy*. 💅

This is perfect if you're:
- 📚 Learning JavaScript patterns and want a real example
- 🧠 Trying to understand IIFEs and closures
- 🔁 Exploring the Fibonacci sequence programmatically
- 💼 Looking for a clean, minimal reference implementation

---

## ✨ Features

| | Feature |
|---|---|
| ⚡ | **Immediately Invoked** — runs the moment Node.js loads it, no setup needed |
| 🧮 | **Fibonacci Sequence** — clean implementation of the classic mathematical sequence |
| 📦 | **Zero Dependencies** — pure JavaScript, no `node_modules` rabbit hole |
| 🎯 | **Minimal & Focused** — does one thing and does it well (we love a single-responsibility queen) |
| 🟢 | **Node.js Ready** — built for the Node.js runtime out of the box |

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) installed on your machine (any recent version will do)

### Run It

```bash
# Clone the repo
git clone https://github.com/farmrecipes67/fibonacci-iife.git

# Navigate into the project
cd fibonacci-iife

# Let it cook 🍳
node index.js
```

That's it. That's the whole setup. No `npm install`, no config files, no drama. It just works. ✅

---

## 🧠 How It Works

The core concept is an **IIFE** — a function that calls itself immediately:

```javascript
(function () {
  // Fibonacci logic lives here
  // It runs instantly when the file is executed
})();
```

The Fibonacci sequence is calculated where each number is the sum of the two before it:

```
F(0) = 0
F(1) = 1
F(n) = F(n-1) + F(n-2)
```

Wrap that logic in an IIFE, run it with Node → profit. 📈

---

## 🛠️ Tech Stack

| Tech | Role |
|------|------|
| **JavaScript (ES6+)** | The language |
| **Node.js** | The runtime |
| **IIFE Pattern** | The architectural vibe |

No frameworks. No bundlers. Just raw JS energy. 🔋

---

## 🎓 Learn More

New to these concepts? Here are some solid resources:

- 📖 [MDN — IIFE](https://developer.mozilla.org/en-US/docs/Glossary/IIFE) — The official docs on Immediately Invoked Function Expressions
- 📖 [Wikipedia — Fibonacci Sequence](https://en.wikipedia.org/wiki/Fibonacci_sequence) — The math behind the magic
- 📖 [Node.js Docs](https://nodejs.org/en/docs/) — For all things Node

---

## 🤝 Contributing

Got ideas to make this even better? PRs are welcome! Whether it's adding memoization, supporting BigInt for massive numbers, or just improving docs — pull up, we're inclusive here. 🫶

1. Fork the repo
2. Create your feature branch (`git checkout -b feature/big-brain-optimization`)
3. Commit your changes (`git commit -m 'Add some fire optimization'`)
4. Push to the branch (`git push origin feature/big-brain-optimization`)
5. Open a Pull Request

---

## 📝 License

Do your thing. Check the repo for license details.

---

<div align="center">

**Built with 💛 and pure JavaScript**

*"In a world full of `npm install`, sometimes all you need is a single file that just runs."*

⭐ Star this repo if it helped you understand IIFEs — it takes mass to push mass 🚀

</div>