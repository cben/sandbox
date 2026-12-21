<style>
* { text-align: start; unicode-bidi: isolate; }
li, h1, h2, h3, h4, h5, h6 { unicode-bidi: plaintext; }
pre, code, .sourceCode, .ltr { direction: ltr; text-align: left; unicode-bidi: -webkit-isolate; unicode-bidi: -moz-isolate; unicode-bidi: isolate; }
*:dir(rtl) { background-color: #ffeeee; }
*:dir(ltr) { background-color: #eeeeff; }

pre, code, .sourceCode { border: 1px solid #aaaaff; }
strong { border: 1px solid #aaffaa; }

</style>

<div dir=auto markdown=1>

# כותרת $\sum_0^\infty\left(\frac{1}{2}\right)$ converges בהחלט

- רשימה
   $\sum_0^\infty\left(\frac{1}{2}\right)^n$ converges
   בהחלט.
  
     1. תת־סעיף $2^n$
  
     2. LTR
        
        Pandoc ~sub~script & ^super^script syntax: H~3~O^+^
        
        Pandoc footnote[^1] syntax^[inline footnote].
  
     3. תת־סעיף 3.

- _Hello world_, הוא אמר.

נוסחה בודדת עם דולרים:

$$
\sum_0^\infty\left(\frac{1}{2}\right)^n
$$

נוסחה בודדת בתחביר של GitLab:

```math
\sum_0^\infty\left(\frac{1}{2}\right)^n
```

נוסחה $`\sum_0^\infty\left(\frac{1}{2}\right)^n`$ בתוך טקסט בחביר של GitLab.

----

> LTR quote?
> 
> -- סופרת לא ידועה

    ```
    שלום עולם!
    LTR code
    ```

## test isolates:

אאא
`בבב ccc`
ddd

אאא
**בבב ccc**
ddd

</div>

## \newcommand

define a command: $\newcommand{\pfrac}[2]{\left(\frac{#1}{#2}\right)} OK$

use it: $\pfrac{3}{4}^n$

## images

```sequence
A --> B: hello
B --> C: hey, have you met A?
C --> A: nice to meet you
```

![](/home/cben/Dropbox/shared-Anat-Beni/images/2021-02-06-21-30-26-image.png)

```mermaid
graph TD;
A-->M-->B;
A-->C-->A-->B;
```

[^1]: Separate footnote
