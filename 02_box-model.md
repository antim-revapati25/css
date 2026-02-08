# CSS Box Model & `box-sizing: border-box` — Complete Notes

This document explains **how the CSS box model works**, how **`box-sizing: border-box` affects layout**, and what happens when **padding or border exceed the declared box size**. It is written as a **single, self-contained note**.

---

## 1. The CSS Box Model (What Makes an Element)

Every element in CSS is a box made of four layers:

```
┌──────────────────────────┐  ← margin (outside)
│  ┌────────────────────┐  │  ← border
│  │  ┌──────────────┐  │  │  ← padding
│  │  │   CONTENT    │  │  │
│  │  └──────────────┘  │  │
│  └────────────────────┘  │
└──────────────────────────┘
```

### Box model parts:

* **Content** → text, images, etc.
* **Padding** → space inside the box
* **Border** → surrounds padding and content
* **Margin** → space outside the box

❗ **Margin is never part of box sizing.**

---

## 2. Default Behavior: `content-box`

By default, CSS uses:

```css
box-sizing: content-box;
```

Example:

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
}
```

### Actual size calculation:

```
Content width = 300px
Padding (left + right) = 40px
Border (left + right) = 4px
-----------------------------
Total visual width = 344px
```

❌ The element becomes larger than 300px

---

## 3. `box-sizing: border-box`

When you use:

```css
box-sizing: border-box;
```

The declared width and height represent the **TOTAL size** of the element, including:

* content
* padding
* border

Margin is still outside.

---

## 4. Normal `border-box` Calculation

Example:

```css
.box {
  width: 300px;
  padding: 20px;
  border: 2px solid black;
  box-sizing: border-box;
}
```

### Browser calculation:

```
Total width = 300px
Border (left + right) = 4px
Padding (left + right) = 40px
Remaining space for content = 256px
```

✔ The element stays exactly **300px wide**
✔ The content area shrinks

---

## 5. Important Rule (Key Concept)

> **With `border-box`, padding and border reduce the content size, not the element size.**

---

## 6. Edge Case: Padding or Border Larger Than the Box

Consider this example:

```css
.box {
  width: 50px;
  height: 50px;
  border: 100px solid red;
  box-sizing: border-box;
}
```

### What is being requested:

```
Total width = 50px
Border left = 100px
Border right = 100px
```

This is mathematically impossible because the border alone is larger than the declared size.

---

## 7. What the Browser Actually Does

In this case:

* Content size is reduced to **0px**
* Padding (if any) is also reduced to **0px**
* Borders are still rendered at full size

❗ **The element visually becomes larger than the declared width and height.**

So even with `box-sizing: border-box`, the final visual size can exceed the declared size when:

```
(border + padding) > declared width/height
```

---

## 8. Final Rules to Remember

1. Margin is always outside the box
2. `border-box` includes content, padding, and border in width/height
3. Content shrinks first
4. Content never becomes negative
5. Borders and padding are never clipped
6. If padding + border exceed the box, the element grows visually

---

## 9. One-Line Summary

> **`box-sizing: border-box` keeps the total size fixed only while padding and border fit inside it; if they exceed it, the element will appear larger than the declared size.**

---

These notes fully explain normal behavior and edge cases of the CSS box model in one place.
