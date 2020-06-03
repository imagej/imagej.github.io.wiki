1. Set the `use_math` variable to `true` in the front matter.

```
---
title: Page Title
layout: page
use_math: true
---
```

2. Type your math forumula using TeX (you can check out how here: [LaTeX/Mathematics](https://en.wikibooks.org/wiki/LaTeX/Mathematics)). _Note: Because MathJax 3 broke support for MathJax 2 style equations parsed by the Kramdown, equations are only recognized by the `$$` tag._

Example:

```
When $$a \ne 0$$ , there are two solutions to $$(ax^2 + bx + c = 0)$$ and they are

$$x = {-b \pm \sqrt{b^2-4ac} \over 2a}.$$

Wow such pretty math!

```

![Math equations](https://github.com/imagej/imagej.github.io/blob/jekyll-prototype/images/readme/math.png)