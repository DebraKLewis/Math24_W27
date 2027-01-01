---
# try also 'default' to start simple
theme: default
download: true
# random image from a curated Unsplash collection by Anthony
# like them? see https://unsplash.com/collections/94734566/slidev
background: https://cover.sli.dev
# some information about your slides (markdown enabled)
title: Ordinary Differential Equations Winter 2027
info: Lecture notes for Math 24, Ordinary Differential Equations, Winter 2027 

# apply UnoCSS classes to the current slide
class: text-center
# https://sli.dev/features/drawing
drawings:
  persist: false
# slide transition: https://sli.dev/guide/animations.html#slide-transitions
transition: slide-left
# enable Comark Syntax: https://comark.dev/syntax/markdown
comark: true
# duration of the presentation
duration: 65min
pwa: false
hideInToc: true

# Default is 980. A smaller number makes all content appear larger.
canvasWidth: 850

---

# Differential Equations

## Math 24 $\qquad \qquad \qquad {}$ Winter 2027

<div @click="$slidev.nav.next" class="mt-12 py-1" hover:bg="white op-10">
  Press Space for next page <carbon:arrow-right />
</div>


---
zoom: 0.9
---

## Navigation

Hover on the bottom-left corner to see the navigation's controls panel, [learn more](https://sli.dev/guide/ui#navigation-bar)

### Keyboard Shortcuts

|                                                     |                             |
| --------------------------------------------------- | --------------------------- |
| <kbd>right</kbd> / <kbd>space</kbd>                 | next animation or slide     |
| <kbd>left</kbd>  / <kbd>shift</kbd><kbd>space</kbd> | previous animation or slide |
| <kbd>up</kbd>                                       | previous slide              |
| <kbd>down</kbd>                                     | next slide                  |
| <kbd>g</kbd>                                        | 'go to': search             |
| <kbd>o</kbd>                                        | 'overview': grid of slides  |

<!-- https://sli.dev/guide/animations.html#click-animation -->
<img
  v-click
  class="absolute -bottom-9 -left-7 w-80 opacity-50"
  src="https://sli.dev/assets/arrow-bottom-left.svg"
  alt=""
/>
<p v-after class="absolute bottom-23 left-45 opacity-30 transform -rotate-10">Here!</p>

---

## Concise table of contents 
<br/>

<!-- <div class="text-sm class:children:text-xs"> -->
  <Toc  columns="1" minDepth="1" maxDepth="1" />
<!--  </div> -->

<Spacer/>

Jump to a "section" for a list of topics in that section.

<!--
---
src: topics/test_magic_move.md
---
-->

---
src: topics/Math 24 slides 1.md
---

---
src: topics/Math 24 slides 2.md
---
<!--
---
src: topics/Math 24 slides 2 old.md
---

---
src: topics/Math 24 slides 3 2.md
---

---
src: topics/Math 24 slides 3 F25.md
---
-->

---
src: topics/Math 24 slides 3.md
---

---
src: topics/Math 24 slides 3b.md
---

---
src: topics/Math 24 slides 4 (modeling).md
---

---
src: topics/Math 24 slides 4b.md
---

---
src: topics/Math 24 slides 5b.md
---

---
src: topics/Math 24 slides 6.md 
---

---
src: topics/Math 24 slides 7 F25.md
---

---
src: topics/Math 24 slides 7.md
---

<!-- 
---
src: topics/Math 24 slides 8 F25.md
---

---
src: topics/Math 24 slides 8 old.md
---

---
src: topics/Math 24 slides 8a F25.md
---

---
src: topics/Math 24 slides 8a.md
---

---
src: topics/Math 24 slides 8b.md
---

---
src: topics/Math 24 slides 8m F25.md
---

---
src: topics/Math 24 slides 9 old.md
---

---
src: topics/Math 24 slides 9 sidebar.md
---

---
src: topics/Math 24 slides 9.md
---

---
src: topics/Math24 slides linalg.md
---

---
src: topics/Math 24 slides 10 F25.md
---

---
src: topics/Math 24 slides 10 old.md
---

---
src: topics/Math 24 slides 10.md
---

---
src: topics/Math 24 slides 10b.md
---

---
src: topics/Math 24 slides 11 F25.md
---

---
src: topics/Math 24 slides 11 new.md
---

---
src: topics/Math 24 slides 11.md
---


Split and move - contains Euler's method and spectral methods

---
src: topics/Math 24 slides 12.md
---
-->

<!--
---
src: topics/Math 24 slides 13.md
---

---
src: topics/Math 24 slides 14 and on use later.md
---

---
src: topics/Math 24 slides 14 F25.md
---

---
src: topics/Math 24 slides 14.md
---

---
src: topics/Math 24 slides 15 add on F25.md
---

---
src: topics/Math 24 slides 15 F25.md
---

---
src: topics/Math 24 slides 15 new.md
---

---
src: topics/Math 24 slides 15.md
---

---
src: topics/Math 24 slides 16 F25.md
---

---
src: topics/Math 24 slides 16.md
---

---
src: topics/Math 24 slides 17 F25.md
---

---
src: topics/Math 24 slides 17.md
---

---
src: topics/Math 24 slides 18 F25.md
---

---
src: topics/Math 24 slides 18.md
---

---
src: topics/Math 24 slides 19 F25.md
---

---
src: topics/Math 24 slides 19.md
---

---
src: topics/Math 24 slides 20.md
---

---
src: topics/Math 24 slides 21 F25.md
---

---
src: topics/Math 24 slides 21.md
---

---
src: topics/Math 24 slides 22 F25.md
---

---
src: topics/Math 24 slides 22.md
---

---
src: topics/Math 24 slides 23.md
---

---
src: topics/Math 24 slides 24.md
---

---
src: topics/Math 24 slides 25 F25.md
---

---
src: topics/Math 24 slides 25.md
---

---
src: topics/Math 24 slides 26 F25.md
---

---
src: topics/Math 24 slides 24 F25.md
---

---
src: topics/Math 24 slides 25 F25A.md
---

---
src: topics/Math 24 slides 5 (modeling).md
---

---
src: topics/Math 24 slides 27 F25.md
---

---
src: topics/Math 24 F24 final review.md
---

---
src: topics/Math 24 slides long.md
---

---
src: test_magic_move.md
---

-->

---

## Blank slides

---

---

---

---

---

---

---