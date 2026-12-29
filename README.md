# Find Discontinuities (`finddiscont`) for TI-Nspire CX II NON-CAS and CAS

<img width="472" height="353" alt="image" src="https://github.com/user-attachments/assets/4ceaacc3-b882-47fc-a2d3-6948dcfcb9cb" />


The problem this function suite solves is that the calculator graph can draw a line straight through a missing point. 

For example, $(x^2-9)/(x-3)$ looks like $y=x+3$, but the original denominator is zero at $x=3$. 

Run **`finddiscont()`** to locate the hole, even when the graph cursor skips it.

**Version 10 · Non-CAS · TI-Nspire BASIC**

[Calculator document](./FindDiscont.tns) · [Install in MyLib](#install-in-mylib) · [Examples](#examples) · [Function reference](#function-reference)

## Quick start

Open `FindDiscont.tns`, go to Calculator page **1.18**, and enter the original expression in quotes. Use **radians** for the examples.

```text
finddiscont("(x^2-9)/(x-3)",-10,10)
```

Expected result: `"Hole (3, 6)"`

The cancellation explains both coordinates.

$$
\frac{x^2-9}{x-3}=\frac{(x-3)(x+3)}{x-3}=x+3,\qquad x\ne3
$$

$$
\lim_{x\to3}f(x)=6,\qquad f(3)\text{ is undefined.}
$$

If you enter `"x+3"` instead, the original exclusion is gone. The scanner has no way to recover it.

## Install in MyLib

Use this setup to call the function from other documents and problems.

1. Download [FindDiscont.tns](./FindDiscont.tns). Keep the versioned original as a backup.
2. Rename a copy to **`finddiscont.tns`**. This makes the library name match the examples below. Check that the extension appears only once.
3. Connect the handheld over USB. Use the TI-Nspire software to copy the renamed file into **My Documents → MyLib** on the handheld. Put it directly inside `MyLib`.
4. On the handheld, open **My Documents**, press **doc**, then select **Refresh Libraries**. To use it on the computer too, place a copy in the computer's TI-Nspire `MyLib` folder and choose **Tools → Refresh Libraries** there.
5. Open a **new document** and add a Calculator page. Open **Catalog → Libraries**, expand `finddiscont`, and select the public function. Alternatively, type this test using one backslash.

```text
finddiscont\finddiscont("(x^2-9)/(x-3)",-10,10)
```

You should see `"Hole (3, 6)"`. The first name identifies the library file. The second identifies the function. Within problem 1 of the original document, use the short name `finddiscont(...)`.

**Updating an installation:** Back up any edits, replace the installed copy under the same name, and refresh libraries again. If you edited a definition in Program Editor, use **Check Syntax & Store**, save the document, then refresh.

See the [TI-Nspire software guide, Libraries chapter](https://education.ti.com/-/media/ti/education/files/resources/getting-started-on-ti-technology/ti-nspire-cx-ii/ti-nspire_cx_prem_ts_guidebook_en.pdf#page=542) for library names, access and installation.

## Using the document

| Page | What to do |
| --- | --- |
| 1.1 · Notes | Run the 21 examples. Press Enter in a test MathBox to recalculate and compare it with the expected result. |
| 1.2–1.17 · Graphs | Inspect the 16 prepared examples. The Notes headings identify the corresponding pages. |
| 1.18 · Calculator | Edit the quoted expression and the two bounds to test a new function. |
| 1.19 onward · Program Editor | Inspect the public function and its private helpers. |

The graph pages contain prepared functions and markers. Changing a test string or calling the library in another document returns a report. It leaves those graphs unchanged.

![Four graphs showing the hole at (3,6), a jump from −1 to 1, an included endpoint at (4,0), and a continuous curve approaching −1 and 1.](./FindDiscont_examples.png)

**Reading the graphs:** Open circles mark excluded points. The filled point at $(4,0)$ belongs to $y=\sqrt{x-4}$. The vertical guide at $x=4$ marks the domain boundary. In the lower-right graph, the dashed lines are the two horizontal asymptotes of $x/\sqrt{x^2+1}$.

## Function reference

### `finddiscont(f,a,b)`

The only public function searches for discontinuities and domain boundaries in the requested interval. It also checks for horizontal asymptotes in each direction independently of the interval.

| Argument | Type | Meaning |
| --- | --- | --- |
| `f` | String | Original expression in `x`, such as `"1/(x-2)"`. Omit `y=` and `f(x)=`. |
| `a` | Real number | Lower bound of the finite search. |
| `b` | Real number | Upper bound. Must be greater than `a`. |

Use `*` for multiplication, `^` for powers and parentheses around compound numerators and denominators. For example, `"1/x-2"` means $\frac1x-2$, while `"1/(x-2)"` means $\frac1{x-2}$.

The built-in parser recognizes decimals, `x`, `pi` or `π`, `e`, arithmetic operators, `sqrt` or `√`, `abs`, `sin`, `cos`, `tan`, `sec`, `csc`, `cot`, `ln`, `log`, `exp`, `floor`, `arctan` and `atan`. Other expressions may use the calculator's native expression evaluator.

### Reading a report

One result is a string. Multiple results form a list of strings. For example,

```text
finddiscont("(x^2-5*x+6)/(x^2-4*x+3)",-5,5)
```

Expected output, allowing for display rounding:

```text
{"VA x=1","Hole (3, 0.5)","HA both y=1"}
```

Factoring gives

$$
\frac{(x-2)(x-3)}{(x-1)(x-3)}=\frac{x-2}{x-1},\qquad x\ne1,3.
$$

The remaining denominator gives a vertical asymptote at $x=1$. The canceled factor leaves a hole at $(3,\frac12)$. The leading coefficients give $y=1$ at both ends.

| Report | Interpretation |
| --- | --- |
| `Hole (c, L)` | Both sides appear to approach $L$, but the original expression excludes the point or gives a different value. |
| `Jump x=c L=... R=...` | The finite left and right limits differ. |
| `VA x=c` | Vertical asymptote. A domain-boundary suffix indicates that one side is outside the real domain. |
| `Domain boundary x=c` | A real branch starts or ends here. Check the original expression to decide whether the endpoint is included. |
| `Oscillatory or unresolved x=c` | The nearby samples fail to establish a stable classification. |
| `HA both`, `HA -∞`, `HA +∞` | Horizontal asymptote at both ends, the negative end or the positive end. `≈` marks a numerical estimate. An omitted direction means no HA was detected there. |
| `No discontinuities found` | The finite search found none. A horizontal asymptote can still appear in the same report. |

## Examples

These calls use the short name. Outside the library document, prefix each call with `finddiscont\`. The tables give the mathematical meaning of the expected results. Decimal precision depends on the display settings.

| Graph | Try this in Calculator | Expected result |
| --- | --- | --- |
| 1.2 | `finddiscont("(x^2-9)/(x-3)",-10,10)` | Hole at $(3,6)$. |
| 1.3 | `finddiscont("sin(x)/x",-5,5)` | Hole at $(0,1)$. HA $y=0$ at both ends. |
| 1.4 | `finddiscont("(x^2-2)/(x-sqrt(2))",-5,5)` | Hole at $(\sqrt2,2\sqrt2)$. |
| 1.5 | `finddiscont("1/(x-3)",-10,10)` | VA $x=3$. HA $y=0$ at both ends. |
| 1.6 | `finddiscont("1/(x^2)",-5,5)` | VA $x=0$. HA $y=0$ at both ends. |
| 1.7 | `finddiscont("abs(x)/x",-5,5)` | Jump at zero. Left limit $-1$, right limit $1$. HAs $-1$ and $1$, respectively. |
| 1.8 | `finddiscont("tan(x)",0,3)` | VA $x=\pi/2\approx1.570796$. |
| 1.9 | `finddiscont("ln(x-2)",0,5)` | VA and domain boundary at $x=2$. |
| 1.10 | `finddiscont("sqrt(x-4)",0,8)` | Domain boundary at $x=4$. The endpoint is included. |
| 1.11 | `finddiscont("(x+1)/(x-2)",-5,5)` | VA $x=2$. HA $y=1$ at both ends. |
| 1.12 | `finddiscont("x^2+3*x+1",-10,10)` | No discontinuities found. |
| 1.13 | `finddiscont("sin(x)+x/2",-10,10)` | No discontinuities found. |
| 1.14 | `finddiscont("(x^2-5*x+6)/(x^2-4*x+3)",-5,5)` | VA $x=1$, hole at $(3,0.5)$ and HA $y=1$ at both ends. |
| 1.15 | `finddiscont("1/(x^2-4)",-5,5)` | VAs $x=-2$ and $x=2$. HA $y=0$ at both ends. |
| 1.16 | `finddiscont("((13*x-7)*(x+2))/(13*x-7)",-2,2)` | Hole at $(7/13,33/13)$. |
| 1.17 | `finddiscont("sin(1/x)",-1,1)` | Oscillatory or unresolved at zero. HA $y=0$ at both ends. |

### Horizontal asymptotes

All five functions below are continuous on $[-5,5]$. The two columns describe what happens far outside that interval.

| Call | $x\to-\infty$ | $x\to+\infty$ |
| --- | --- | --- |
| `finddiscont("(2*x^2+1)/(x^2+4)",-5,5)` | $y=2$ | $y=2$ |
| `finddiscont("x/sqrt(x^2+1)",-5,5)` | $y=-1$ | $y=1$ |
| `finddiscont("exp(-x)",-5,5)` | No HA | $y=0$ |
| `finddiscont("arctan(x)",-5,5)` | $y=-\pi/2$ | $y=\pi/2$ |
| `finddiscont("sin(x)",-5,5)` | No HA | No HA |

**Why two different limits?** The square root satisfies $\sqrt{x^2}=|x|$. For $x\ne0$,

$$
\frac{x}{\sqrt{x^2+1}}=\frac{x}{|x|}\frac{1}{\sqrt{1+1/x^2}}.
$$

The second factor approaches $1$ in both directions. The first factor is $-1$ on the left and $1$ on the right.

## How the private functions work

The source code files contains one UTF-8 `.txt` file per definition. `finddiscont.txt` uses `LibPub`. The 16 helpers below use `LibPriv`. Install the `.tns` file for normal use. The text files are for reading, editing and comparing versions.

### Parse and evaluate

| Helper | Purpose and use |
| --- | --- |
| `fdclean(s)` | Normalizes spaces, uppercase `X`, minus signs, multiplication and division symbols, `sqrt(` and `pi` before parsing. |
| `fdcode(s)` | Encodes a cleaned expression as a list of operations in postfix order. An empty list signals that the parser could not encode it. |
| `fdv(ops,t)` | Evaluates the operation list at $x=t$. Calls `fdraw` for a string. Uses $10^{90}$ internally to mark an invalid sample. |
| `fdraw(s,t)` | Substitutes a parenthesized numeric value for `x` in a native expression, evaluates it with `expr()` and checks the returned value. |
| `fdatan(t)` | Approximates arctangent in radians using reciprocal and half-angle identities followed by a short power series. |

### Find candidate points

| Helper | Purpose and use |
| --- | --- |
| `fdrat(ops,lo,hi)` | Handles supported polynomials and ratios through degree two. Compares root multiplicities for holes and poles, then uses leading terms for horizontal limits. An empty report requests the general scan. |
| `fddens(s)` | Extracts denominator expressions following division signs. Parentheses preserve a compound denominator. |
| `fdargs(s,nm)` | Collects arguments of a named function, including nested groups. For example, `fdargs("ln(x-2)","ln")` returns `{"x-2"}`. |
| `fdroots(g,a,b)` | Searches an auxiliary expression for zeros on the interval. Uses crossing and local-minimum checks to refine candidates. |
| `fdbis(g,a,b)` | Bisects an interval whose endpoints have opposite signs. Rejects a suspected pole if the residual fails to shrink sufficiently. |
| `fdminzero(g,a,b)` | Minimizes the absolute residual around a possible root that touches the axis without crossing it. |
| `fdidx(xs,c)` | Finds the one-based index of a nearby candidate, or zero if none matches. This merges duplicate detections. |
| `fdscan(s,a,b,known)` | Scans 160 subintervals for jumps and transitions into or out of the real domain. Returns the valid sample count followed by additional candidates. |
| `fdloc(s,a,b)` | Narrows a flagged interval by following the domain transition or larger change in function value. |

### Classify and report

| Helper | Purpose and use |
| --- | --- |
| `fdclass(s,c,a,b,forcedv)` | Compares samples approaching $c$ from each side. The flag identifies a structural candidate. The first result element is the classification code, followed by values used to construct the message. |
| `fdends(ops,report)` | Samples both directions independently and appends numerical HA estimates to the finite report. Tries smaller arguments for exponential overflow and larger ones for slow convergence. |

The classification codes are `0` for no report, `1` for a hole, `2` for a jump, `3` for a vertical asymptote, `4` for a domain boundary and `5` for oscillatory or unresolved behavior.

## Limitations and troubleshooting

- **Finite sampling can miss features.** Closely spaced roots, narrow gaps and rapid oscillations can escape the scan. Narrow the interval around a suspected point and check the original denominator separately.
- **A horizontal limit estimate can be wrong.** A slowly growing function may appear flat. A slowly converging function may fail the tolerance test. Compare leading terms or use a known limit when possible.
- **Domain boundaries need interpretation.** For example, $\sqrt{x-4}$ includes $4$, while $\ln(x-2)$ excludes $2$. Check the endpoint value before deciding whether the function is continuous there.
- **Precision matters.** Nearby candidates can merge. Very large intermediate values, overflow and values near the invalid-sample marker can prevent a classification.
- **Use radians.** The sine-limit and inverse-tangent examples assume radian measure.
- **Native fallback has limits.** Malformed strings, unknown names and invalid native operations can raise a calculator error before `fdraw()` receives a value to check. Use explicit products and balanced parentheses.

| Input or symptom | Expected message or behavior | What to check |
| --- | --- | --- |
| `finddiscont("x",5,5)` | `Use lower < upper` | Supply distinct bounds in ascending order. |
| `finddiscont("",-1,1)` | `Enter a function of x` | Put the expression between straight double quotes. |
| `finddiscont("1/(x-x)",-1,1)` | `Denominator is zero everywhere` | The denominator simplifies to zero for every input. |
| `finddiscont("sqrt(x-4)",0,3)` | `Check input or real domain` | Use an interval that reaches $x=4$, such as `[0,8]`. |
| `finddiscont("1/(x-2)",3,4)` | No finite discontinuity found. HA at $y=0$. | The pole at $x=2$ lies outside the chosen interval. |
| `finddiscont("1/(x-",0,5)` | Possible native syntax error | Complete the denominator, for example `"1/(x-2)"`. |
| `HA -∞ check unavailable` or `HA +∞ check unavailable` | A numerical sample was undefined. | Inspect that direction for domain restrictions or overflow. |
| The function is missing from the Catalog | Library lookup failed. | Check the installed filename, `MyLib` location and library refresh. |
| Check Syntax & Store highlights `Try` in `fdends` or `fdraw` | An earlier definition is still present. | Replace the old library with v10 and refresh. Both v10 definitions omit `Try`, `ClrErr` and `EndTry`. |

## License

MIT License

©2026 Chris Athanas

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

