# Maths (Higher Level) course plan

Structure: *Active Maths 4*, 2nd edition, Book 1 (Folens), 15 chapters / 100 sections, listed in `chapters.json`
(read from the ebook's contents menu on 2026-12-06). One page per chapter, sections as topics, each with its own lab.
Pages are built from `tools/templates/m<n>.html` + `m<n>.json` with `node tools/build-page.js` (subject "maths").
Only titles and structure come from the book; explanations, labs and questions are our own.

| Ch | Title | File | Status |
|----|-------|------|--------|
| 1 | Algebra I (6 sections) | `ch1-algebra-i.html` | Done (2026-12-06) |
| 2 | Algebra II (9) | `ch2-algebra-ii.html` | Done (2026-12-06) |
| 3 | Algebra III (6) | `ch3-algebra-iii.html` | Done (2026-12-06) |
| 4 | Length, Area and Volume (4) | `ch4-length-area-and-volume.html` | Done (2026-12-06) |
| 5 | Real Numbers (6) | `ch5-real-numbers.html` | Done (2026-12-06) |
| 6 | Functions (11) | `ch6-functions.html` | Done (2026-12-06) |
| 7 | Indices and Logarithms (6) | `ch7-indices-and-logarithms.html` | Done (2026-12-06) |
| 8 | Number Patterns, Sequences and Series (6) | `ch8-number-patterns-sequences-and-series.html` | Done (2026-12-06) |
| 9 | Arithmetic (4) | `ch9-arithmetic.html` | Done (2026-12-06) |
| 10 | Financial Mathematics (4) | `ch10-financial-mathematics.html` | Done (2026-12-06) |
| 11 | Proof by Induction (6) | `ch11-proof-by-induction.html` | Done (2026-12-06) |
| 12 | Complex Numbers (10) | `ch12-complex-numbers.html` | Done (2026-12-06) |
| 13 | Differential Calculus I (10) | `ch13-differential-calculus-i.html` | Done (2026-12-06) |
| 14 | Differential Calculus II (5) | `ch14-differential-calculus-ii.html` | Done (2026-12-06) |
| 15 | Integral Calculus (7) | `ch15-integral-calculus.html` | Done (2026-12-06) |

## Chapter 1 contents

Sections: expressions · factorising · algebraic fractions (+, −) · algebraic fractions (×, ÷) · binomial expansions ·
long division. Labs: Area model ((ax + b)(cx + d) as four rectangles, numeric check) · Factor finder (ac pairs, graph
roots) · Common denominator (two-fraction and single-fraction curves overlaid) · Cancel it (factor tiles, flip for ÷,
cancel) · Pascal's triangle (general term of (a + bx)ⁿ) · Divide and check (long-division steps, remainder = f(k) on the
graph). 6 goals, 25 flashcards, 17 quiz questions, 38 glossary terms, 6 trainer types (each sampled 1500×, 0 wrong),
true/false drill, 3 long questions. Exam prep: Paper 1 / Paper 2, 300 marks each.

## Chapter 2 contents

Sections: linear equations · simultaneous (two unknowns) · simultaneous (three unknowns) · quadratic equations ·
one linear and one non-linear · factor theorem · manipulating formulae · unknown coefficients · problem solving.
Labs: Balance (ax + b = cx + d, slide x until level) · Two lines meet (elimination, parallel/same-line cases) ·
Eliminate, eliminate, substitute (random 3×3 system stepped row by row) · Solve a quadratic (discriminant, factors,
roots on the graph) · Line meets curve (circle, parabola, xy = c; tangent detection) · Root hunter (mystery cubic, test
divisors) · Change the subject (6 formulas stepped, numeric check) · Match the coefficients (completed square overlaid,
turning point) · From words to x (rectangle from perimeter and area). 9 goals, 27 flashcards, 18 quiz questions,
36 glossary terms, 6 trainer types (each sampled 1500×, 0 wrong), true/false drill, 3 long questions.

## Chapter 3 contents

Sections: surd equations · linear inequalities · quadratic and rational inequalities · absolute value (modulus) ·
inequalities: proofs · discriminants. Labs: Real or fake root? (√ curve, mirrored −√ dashed, line; fake roots in red) ·
Flip the sign (number line, filled/hollow ends) · Above or below the axis (quadratic, or rational × denominator²) ·
Distance from zero (V-graph vs y = c) · AM ≥ GM by picture (semicircle) · Find k (parabola for k beside Δ(k)).
Shared helpers: solveSet (sign test between critical values) and segText. 6 goals, 21 flashcards, 12 quiz questions,
28 glossary terms, 5 trainer types (each sampled 1500×, 0 wrong), true/false drill, 3 long questions.

## Chapter 4 contents

Sections: 2D shapes · rectangular solids and prisms · cylinders, cones, spheres and hemispheres · trapezoidal rule.
Labs: Flat shapes (triangle ½ab sin C, sector, trapezium, drawn to scale) · Boxes and prisms (oblique 3D cuboid with
diagonal, triangular prism) · Round solids (cylinder, cone with slant height, sphere, hemisphere; volumes in terms of π)
· Strips under a curve (n = 1–16 trapezia, true area by Simpson, error %). 4 goals, 18 flashcards, 11 quiz questions,
27 glossary terms, 6 trainer types (each sampled 1500×, 0 wrong), true/false drill, 3 long questions.

## Chapter 5 contents

Sections: introduction (number systems) · factors, multiples and prime factors · integers and rational numbers ·
irrational numbers · rounding and significant figures · orders of magnitude and scientific notation. Labs: Where does
it live? (nested ℕ ⊂ ℤ ⊂ ℚ ⊂ ℝ with 12 numbers placed) · Prime Venn (HCF/LCM from prime factors) · Stop or repeat?
(long-division digits and remainders, recurring block, back to a fraction) · Spiral of roots (Theodorus spiral,
simplify √n, rationalise) · Zoom and round (d.p./s.f. on a zoomed number line, % error) · Powers of ten (log scale
with landmarks, order of magnitude). 6 goals, 20 flashcards, 12 quiz questions, 25 glossary terms, 6 trainer types
(each sampled 1500×, 0 wrong; exact answers use a per-question tolerance `tol`, added to build-page.js), true/false
drill, 3 long questions.

## Chapter 6 contents

Labs: function machine, arrow diagrams (domain, codomain, range), composite machines, linear/quadratic key features, vertex form, cubic roots and turning points, exponential growth/decay, log graphs, horizontal line test (injective/surjective/bijective), inverse steps, inverse graphs reflected in y = x. Trainer: evaluate, composite, vertex form, inverse, exponential, logarithm.

## Chapter 7 contents

Labs: power ladder (zero and negative indices), index-law tiles (multiply, divide, power, fractional), x-as-index stepper with graphs (incl. hidden quadratic), surd area squares and conjugates, log ruler (product, quotient, power laws), growth/decay time with logs. Trainer: index laws, fractional index, x in the index, surds, log laws, growth time.

## Chapter 8 contents

Labs: growing patterns with difference tables, arithmetic sequence steps on a line, arithmetic series pairing (forwards + backwards rectangle), quadratic sequences (second difference 2a), geometric terms and running totals, infinite series filling a bar a/(1 − r). Trainer: arithmetic term, arithmetic sum, quadratic sequence, geometric term, geometric sum, sum to infinity.

## Chapter 9 contents

Labs: tolerance band and percentage error on a number line, job costing bars (materials, wastage, labour, markup), income tax waterfall (cut-off point, two rates, credits, net income), VAT add/remove with the wrong-method marker. Tax figures are labelled as examples. Trainer: % error, tolerance, costing, income tax, VAT.

## Chapter 10 contents

Labs: present value bars (P growing to F), compound vs simple interest with equivalent monthly rate and doubling time, reducing-balance depreciation bars, savings plan (each payment's growth) and loan repayments (balance and interest/capital split). Trainer: present value, compound, equivalent rate (AER), depreciation, savings plan, loan repayment.

## Chapter 11 contents

Labs: domino chain (base case + inductive step), sigma sums with partial-sum bars, step-by-step proof builder (four statements), standard series (Σr, Σr², Σr³) checked numerically, divisibility table with the key identity, and inequality chart showing where the base case starts. Trainer: Σ linear, Σ r² over a range, Σ r³, divisibility step, smallest base case.

## Chapter 12 contents

Labs: powers of i on the unit circle, Argand diagram with modulus and conjugate, add/subtract/scale as parallelograms, multiplication as turn-and-stretch, division by the conjugate, quadratic roots as a conjugate pair, cubic roots and coefficients, polar form, De Moivre power spiral, and nth roots as a regular polygon. Trainer: modulus, multiply, divide, argument, De Moivre.

## Chapter 13 contents

Labs: slope traced along a curve, limits closing in from both sides (holes, a jump, continuity), chord-to-tangent first principles, and tangent labs for the power, chain, product/quotient, trig, inverse trig and e/ln rules (with slope graphs), plus implicit differentiation on a circle, ellipse and hyperbola. Trainer: power rule, chain rule, product/quotient, e and ln, trig.

## Chapter 14 contents

Labs: second derivative with f′ and f″ graphs and concavity, increasing/decreasing (curve coloured by the sign of f′), turning points and points of inflection with the second derivative test, max/min problems (open box, fence by a wall, can of soup) with a live picture beside the graph, and rates of change (ripple, balloon, particle with velocity and acceleration). Trainer: second derivative, turning points, point of inflection, max/min problems, rates of change.

## Chapter 15 contents

Labs: antiderivative family F(x) + C with parallel tangents, integrating powers and exponential/trig/1/x functions (slope of F matches height of f), definite integrals with signed shading and movable limits, area under a graph (split at roots, net vs total area, midpoint rectangles), area between curves and the trapezoidal rule with adjustable strips and error, and average value as an equal-area rectangle. Trainer: find f from f′, definite integral, e and trig, area, trapezoidal rule, average value.

## Run log

| Date | Built | Usage |
|------|-------|-------|
| 2026-12-06 | Subject set up (15-chapter hub); Chapter 1 Algebra I | weekly 27% → 29%; 5-hour window 44% → 59% |
| 2026-12-06 | Chapter 2 Algebra II | (same session as Chapter 1) |
| 2026-12-06 | Chapter 3 Algebra III | (same session) |
| 2026-12-06 | Chapter 4 Length, Area and Volume | 5-hour window 4% at start; weekly 35% at start |
| 2026-12-06 | Chapter 5 Real Numbers | (same session) |
| 2026-12-06 | Chapter 6 Functions | (same session) |
| 2026-12-06 | Chapter 7 Indices and Logarithms | (same session) |
| 2026-12-06 | Chapter 8 Number Patterns, Sequences and Series | (same session) |
| 2026-12-06 | Chapter 9 Arithmetic | (same session) |
| 2026-12-06 | Chapter 10 Financial Mathematics | (same session) |
| 2026-12-06 | Chapter 11 Proof by Induction | (same session) |
| 2026-12-06 | Chapter 12 Complex Numbers | (same session) |
| 2026-12-06 | Chapter 13 Differential Calculus I | (same session) |
| 2026-12-06 | Chapter 14 Differential Calculus II | (same session) |
| 2026-12-06 | Chapter 15 Integral Calculus | (same session) |
