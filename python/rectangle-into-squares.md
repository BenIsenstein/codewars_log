# Rectangle into Squares

[Train this kata](https://www.codewars.com/kata/55466989aeecab5aac00003e)

Completed on January 3, 2021 at 7:18:11 AM UTC

The drawing below gives an idea of how to cut a given "true" rectangle into squares ("true" rectangle meaning that the two dimensions are different).

<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 600 400" width="500">
<g stroke="#000">
<rect x="50" y="50" width="300" height="300" fill="#a90000"/>
<rect x="350" y="50" width="200" height="200" fill="#236c00"/>
<rect x="350" y="250" width="100" height="100" fill="#00087c"/>
<rect x="450" y="250" width="100" height="100" fill="#7a004e" stroke="none"/>
</g>
<path d="M150 50V350M250 50V350M350 50V350M450 50V350M550 150H50M550 250H50" stroke="#979494" stroke-width="2"/>
<g fill="#fff" font-family="Arial, sans-serif" font-size="28" text-anchor="middle">
<text x="400" y="310">1</text>
<text x="500" y="310">1</text>
<text x="450" y="160">2² = 4</text>
<text x="200" y="210">3² = 9</text>
</g>
</svg>

Can you translate this drawing into an algorithm?

You will be given two dimensions 

1. a positive integer length
2. a positive integer width

You will return a collection or a string (depending on the language; Shell bash, PowerShell, Pascal and Fortran return a string) with the size of each of the  squares.

#### Examples in general form:

(depending on the language)
```
  sqInRect(5, 3) should return [3, 2, 1, 1]
  sqInRect(3, 5) should return [3, 2, 1, 1]
  
  You can see examples for your language in **"SAMPLE TESTS".**
```

#### Notes:

- `lng == wdth` as a starting case would be an entirely different problem and the drawing is planned to be interpreted with `lng != wdth`. (See kata, Square into Squares. Protect trees! http://www.codewars.com/kata/54eb33e5bc1a25440d000891 for this problem). 

  When the initial parameters are so that `lng` == `wdth`, the solution `[lng]` would be the most obvious but not in the spirit of this kata   so, in that case, return `None`/`nil`/`null`/`Nothing` **or**
  return `{}` with C++, `[]` with Perl, Raku.
 - In that case the returned structure of **C** will have its `sz` component equal to `0`. 
 - Return the string `"nil"` with Bash, PowerShell, Pascal and Fortran.



