# CSS Specificity – Rich Visual Flow (Easy to Remember)

---

## 🧠 One-Line Truth

> **CSS does not care about states like `:focus`. It only counts selector specificity.**

---

## 🎨 Rich Visual Specificity Flow (Lowest ➜ Highest)

```
┌───────────────────────────────────────────┐
│                ELEMENTS                  │
│        div  p  input  span               │
│              (0-0-0-1)                  │
└───────────────────────▲───────────────────┘
                        │
┌───────────────────────┴───────────────────┐
│     CLASSES / PSEUDO-CLASSES / ATTRIBUTES │
│   .box  .four  :focus  :hover  [type]    │
│              (0-0-1-0) each              │
└───────────────────────▲───────────────────┘
                        │
┌───────────────────────┴───────────────────┐
│                   IDs                    │
│            #login  #header               │
│              (0-1-0-0)                  │
└───────────────────────▲───────────────────┘
                        │
┌───────────────────────┴───────────────────┐
│               INLINE STYLES               │
│      style="border: 5px solid red"      │
│              (1-0-0-0)                  │
└───────────────────────▲───────────────────┘
                        │
┌───────────────────────┴───────────────────┐
│               !IMPORTANT                  │
│          border: red !important           │
│            (breaks all rules)             │
└───────────────────────────────────────────┘
```
---

# CSS Specificity & `:focus` — Complete Notes (One Clear Example)

These notes explain **CSS specificity from scratch** and clearly show **why `:focus` applies or does NOT apply**, using **one consistent example** throughout. This is written so *any reader* can understand without prior context.

---

## 1️⃣ The HTML / JSX Example (Single Source of Truth)

We will use **this exact structure** in all explanations below:

```jsx
<div className="four">
  <label>Text input:</label>
  <input type="text" />
</div>

<div>
  <label>Text input:</label>
  <input type="text" />
</div>
```

So we have:

* **Input A** → inside a div with class `four`
* **Input B** → inside a normal div (no class)

---

## 2️⃣ The CSS Rules Applied (In This Order)

```css
/* Rule 1: base style for all text inputs */
input[type="text"] {
  border: 3px solid steelblue;
}

/* Rule 2: special style for input inside .four */
.four input[type="text"] {
  border: 2px solid black;
}

/* Rule 3: focus state for any input */
input:focus {
  border: 5px solid red;
}
```

The **order matters** — CSS is read from **top to bottom**.

---

## 3️⃣ CSS Specificity Rule (Official)

Specificity is calculated as:

```
(a, b, c, d)
```

| Level | Counts                              | Examples                   |
| ----- | ----------------------------------- | -------------------------- |
| a     | Inline styles                       | `style=""`                 |
| b     | IDs                                 | `#id`                      |
| c     | Classes, attributes, pseudo-classes | `.box`, `[type]`, `:focus` |
| d     | Elements, pseudo-elements           | `input`, `div`, `::before` |

---

## 4️⃣ Calculate Specificity for Each Rule

### ✅ Rule 1: `input[type="text"]`

* `input` → element → (0,0,0,1)
* `[type="text"]` → attribute → (0,0,1,0)

**Total specificity**

```
(0,0,1,1)
```

---

### ✅ Rule 2: `.four input[type="text"]`

* `.four` → class → (0,0,1,0)
* `[type="text"]` → attribute → (0,0,1,0)
* `input` → element → (0,0,0,1)

**Total specificity**

```
(0,0,2,1)
```

👉 This rule is **more specific** than Rule 1.

---

### ✅ Rule 3: `input:focus`

* `:focus` → pseudo-class → (0,0,1,0)
* `input` → element → (0,0,0,1)

**Total specificity**

```
(0,0,1,1)
```

👉 Same specificity as Rule 1, **less than Rule 2**.

---

## 5️⃣ What Happens BEFORE Focus (Page Load)

### Input A (inside `.four`)

Matching rules:

* Rule 1 → applies
* Rule 2 → applies (more specific)

✅ **Final border** → black (`.four input[type="text"]` wins)

---

### Input B (outside `.four`)

Matching rules:

* Rule 1 → applies
* Rule 2 → does NOT apply

✅ **Final border** → steelblue

---

## 6️⃣ What Happens WHEN Input is Focused

### 🔹 Input B (outside `.four`)

Matching rules:

* Rule 1 → applies
* Rule 3 → applies

Specificity comparison:

```
(0,0,1,1)  vs  (0,0,1,1)
```

Same specificity → **last rule wins**

✅ **Final border** → red (`input:focus`)

---

### 🔹 Input A (inside `.four`)

Matching rules:

* Rule 1 → applies
* Rule 2 → applies
* Rule 3 → applies

Specificity comparison:

```
Rule 2: (0,0,2,1)
Rule 3: (0,0,1,1)
```

👉 **Rule 2 is more specific**, so it overrides `input:focus`.

❌ **Red border does NOT appear**

✅ **Black border stays**

---

## 7️⃣ Why `:focus` Did NOT Apply (Core Reason)

> `:focus` does NOT automatically override other rules.

It must **win the specificity battle**.

In this example:

```
.four input[type="text"]  >  input:focus
```

So focus styling is blocked.

---

## 8️⃣ Correct Way to Make Focus Work for `.four`

```css
.four input[type="text"]:focus {
  border: 5px solid red;
}
```

Specificity:

```
(0,0,3,1)
```

Now:

* focus applies
* logic is clear
* no hacks

---

## 9️⃣ Final Rules to Remember (Lock These In)

1️⃣ Calculate **total specificity** (add everything)
2️⃣ Higher specificity wins
3️⃣ If equal → last rule wins
4️⃣ Pseudo-classes (`:focus`) are **not special** — they compete like classes

---

## 🎯 Interview-Ready One-Liner

> "Pseudo-classes like `:focus` have the same specificity as classes, so they can be overridden by a more specific selector unless included in that selector."

---

These notes now fully explain **which example**, **which input**, **which rule**, and **why the behavior happens** — end to end.


---

## 🎯 Where `:focus` Actually Lives

```
:focus
   ↓
Same level as .class and [attribute]
NOT above them
```

This is the **core reason** your focus style didn’t apply inside `.four`.

---

## 🔍 Your Real Example (Mapped Visually)

### Focus selector

```css
input:focus
```

```
Elements      → 1 (input)
Pseudo-class  → 1 (:focus)
Total         → 0-0-1-1
```

---

### Parent-specific selector

```css
.four input[type="text"]
```

```
Classes       → 1 (.four)
Attributes    → 1 ([type])
Elements      → 1 (input)
Total         → 0-0-2-1  ✅ WINS
```

➡ Even during focus, **the more specific selector wins**.

---

## ✅ Correct Way to Write Focus Styles

```css
.four input[type="text"]:focus {
  border: 5px solid red;
}
```

This works because:

* It matches the **same element**
* It has **higher specificity**

---

## 🧠 Memory Hook (Never Forget)

> **ID beats class, class beats element — and `:focus` is just a class.**

---

## 🎤 Interview-Perfect Line

> "Pseudo-classes don’t have special priority; they follow normal CSS specificity rules."

---

📌 You can copy this file directly into GitHub as `README.md`.
