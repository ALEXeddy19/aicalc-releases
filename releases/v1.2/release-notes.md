- Sums of powers of π and e now stay exact instead of turning into decimals: π² + π³, π + e,
  (π + 1)² = π² + 2π + 1, π²/6 + π/2 = (π² + 3π)/6, and (π + e)² − π² − e² − 2πe gives exactly 0.
  Integrals, derivatives, equation solutions and matrices give such answers exactly too:
  ∫₀^π (x + 1) dx = (π² + 2π)/2, solve(x − π − e) = π + e, and [[π, 1], [1, e]]² has the entries
  π² + 1, π + e and e² + 1. A value such as (π + 1)/2 is now written with π first, as (π + 1)/2
  rather than (1 + π)/2, and 1 − π, e − 2 and π − 3 keep the order you would write by hand.
- Square roots join these sums too: π + √2, (π + √2)² = π² + 2√2π + 2, π + √2π = (1 + √2)π and
  √2π + √3e stay exact, and solve(√2x − π − 1) gives (√2π + √2)/2.
- Fractions of these sums stay exact too, in lowest terms: 1/(π + 1), (π² − 1)/(π + 1) = π − 1,
  1/(π + 1) + 1/(π − 1) = 2π/(π² − 1), and the inverse of [[π, 1], [1, e]] has entries such as
  e/(πe − 1).
- Common factors cancel when π and e appear together too: (π² − e²)/(π − e) = π + e and
  (π³ − e³)/(π² − e²) = (π² + πe + e²)/(π + e); powers such as √π are handled the same way.
  Decimal results that are quotients of such sums, as from an integral, are recognised:
  (e − 2)/(πe − 1).
- Functions of matrices (exp, ln, square roots, sin, cos and the others, and fractional powers)
  are exact when the eigenvalues and the function's values at them are: triangular matrices,
  repeated eigenvalues and matrices of fractions with exact eigenvalues. For example
  exp([[2, 1], [1, 2]]) has the entries (e³ ± e)/2, exp([[2, 1], [0, 2]]) = e²·[[1, 1], [0, 1]], and
  √[[2, 1], [1, 2]] has the entries (√3 ± 1)/2.
- A sum with a negative power of π or e is written over one denominator: π + 1/π = (π² + 1)/π.
- Logarithms are exact: ln of a fraction is kept as a combination of logarithms of primes and
  shown combined, so ln 2 + ln 3 = ln 6, ln 8 / ln 2 = 3, log₄ 8 = 3/2, ln(10¹⁰⁰) = 100 ln 10,
  ln(√2) = (ln 2)/2 and ln(−2) = ln 2 + πi; e raised to them gives the number back
  (e^(ln 2 + 1) = 2e). Results such as ∫₁² dx/x = ln 2, artanh(1/2) = (ln 3)/2, an exponential
  fit's rate ln 2, and ln of a matrix ([[ln 2, ln(3/2)], [0, ln 3]]) are shown exactly too.
- Logarithms now mix with π, e and each other like any other constant: π + ln 2,
  ln 2 · ln 3, (ln 2)², 1/(π + ln 2) and e^(π + ln 3) = 3e^π are exact, and so is ln π
  (ln(2π²) = 2 ln π + ln 2). A quotient of logarithms is a logarithm to another base, kept as
  typed: log₂ 3, log₇ 10, log₄ 3, and solve(2^x − 3) = log₂ 3.
- An exact result too long to read at a glance, such as (π + e)⁶ written out in seven terms, is
  shown as a decimal first and the result-mode button reads "≈ ▸": tap it to see the exact
  form, and tap again to go back. Only forms with π, e or logarithms can be long: surds such as
  sin 3° are shown at once, as before, and a matrix or system is judged entry by entry.
- Linear equations and systems are now solved exactly, whatever their coefficients:
  solve((π + 1)x − 1) = 1/(π + 1), and πx + y = 1, x + ey = 2 gives x = (e − 2)/(πe − 1),
  y = (2π − 1)/(πe − 1). Other equations are solved as before.
- New on the Core page, written in mathematical notation:
  - ⌊x⌉ rounds to the nearest whole number, halves away from zero: ⌊2.5⌉ = 3, ⌊−2.5⌉ = −3.
  - ⌊x⌉ₙ rounds to n decimal places and shows a decimal: ⌊π⌉₃ = 3.142. A negative n rounds to
    tens, hundreds and so on: ⌊1234.5⌉₋₂ = 1200.
  - trunc(x) drops the decimals, rounding toward zero: trunc(−2.7) = −2.
  - {x} is the fractional part x − ⌊x⌋, between 0 and 1: {−2.7} = 0.3, and {π} = π − 3 exactly.
  - sgn(x) is −1, 0 or 1.
  All five are decided exactly, even for values extremely close to a rounding boundary such as
  ⌊3√2 − 17/4⌉ = 0, and they work on every entry of a matrix.
- A new Probability page, written the way statistics books write it:
  - normal distribution: the density f, P(X ≤ x), P(a ≤ X ≤ b) and the inverse F⁻¹, with
    N(μ, σ²) in the subscript, for example P_N(100, 15²)(85 ≤ X ≤ 115) = 0.6827;
  - binomial B(n, p) and Poisson Po(λ): P(X = k) and P(X ≤ k), exact fractions when short
    (P_B(10, 0.5)(X = 5) = 63/256) and fast even for a million trials;
  - Student's t and χ²: P(X ≤ x) and the inverse, for critical values such as F⁻¹_t(10)(0.975)
    = 2.2281.
  Every answer is computed to full precision, even far out in the tails.
- More on the Core page:
  - roots(p) lists every root of a polynomial of degree up to 32, exactly where it can: roots(x² − x − 1)
    gives (1 ± √5)/2, roots(x³ − 1) gives 1 and (−1 ± √3 i)/2, and repeated roots are listed again.
    The new setting "Highest polynomial degree" takes it up to degree 100.
  - Angles in degrees, minutes and seconds: type 30°15′36″, or press →°′″ after a value. In DEG mode
    sums and multiples of such angles (or times) answer in °′″: 1°45′ + 2°30′ = 4°15′0″.
  - Hold the fraction key for a mixed number such as 2⅓; a calculation typed with mixed numbers
    answers with one: 2⅓ + 1½ = 3⅚.
  - Repeating decimals with a bar: 0.3̅ = 1/3 and 1.23̅4̅ = 611/495.
  - The Beta function B(a, b), Bessel functions Jₙ(x) and Yₙ(x), Fibonacci numbers Fₙ, and hypot(a, b).
- Two new keypad pages. **Constants**: twenty physical constants (CODATA 2022, SI units) such as
  c, h, ħ, e, mₑ, N_A, k, R, G and ε₀, written upright so they never clash with letter variables.
  **Conversions**: 34 unit conversions (length, area, volume, speed, mass, pressure, energy,
  power and temperature); type a value, then the key, as in 5 in→cm = 12.7. Both give decimal
  answers.
- Random numbers on the Probability page: Ran# (a real number from 0 up to 1), RanInt(a, b) for a
  whole number from a to b (add a third number n for a row of n of them), and Ran_{N(μ,σ²)} for a
  normal random value. Every press of = draws new numbers.
- Quartiles and percentiles on the Statistics page: Q₁ and Q₃ (median of each half, as on Casio
  and TI calculators; change the subscript to 0, 2 or 4 for min, median or max), the IQR, P_k for
  any k from 0 to 100 (interpolated as in spreadsheets), and a five-number summary Q₀ to Q₄.
- Correlation and curve fitting on the Statistics page, for paired data typed as two vectors:
  Pearson's r_{xy}, the covariances σ_{xy} (population) and s_{xy} (sample), and least-squares
  fits y = a + bx, y = a + bx + cx² and y = ae^{bx}, shown as the coefficients a, b (and c).
  Exact data give exact answers: r = √15/5, and Celsius to Fahrenheit fits a = 32, b = 9/5.
- Vectors on the Matrices page, in vector notation: the dot product ⟨u, v⟩, the cross product
  u × v, the length ‖v‖, the unit vector v̂, the angle ∠(u, v) and the projection proj_v(u). Exact
  answers stay exact: ‖(1, 2, 3)‖ = √14 and ∠((1, √3), (√3, 1)) = π/6. Two rows or two columns
  of length 3 multiplied with × give the cross product, since they have no matrix product.
- Functions now show what goes in each empty box, the same way f(x)= shows its x: croot shows
  croot(z, n, k), rootunity shows rootunity(n, k), modpow shows modpow(a, b, m), the integral and
  sum show their bounds a and b, log shows its base b, and onesComp shows onesComp(x, bits). The
  name under the cursor is blue, the others are grey, and each one disappears as soon as you type
  in its box. Backspace brings it back when the box is empty again. Boxes that explain themselves
  keep a plain box: a box alone in its own brackets, such as the expression of ∫(□) or the value of
  log_b(□), and fractions, powers and functions such as sin.

## Fixed

- Values extremely close to a whole number or fraction are no longer rounded to it: cos(10⁻²²) was
  1 and is now 0.99…95 (bug #46).
- W(−1/e) is now exactly −1; it showed −0.99999999999999999999999999992… (bug #47).
- The constant e typed after a number is no longer read as scientific notation: 11e − 2 was
  0.11 and 2e + 1 was 20; they are now 11e − 2 = 27.90… and 2e + 1 = 6.44… (bug #39).
- Very small decimals lost significant digits: values below 10⁻⁷ now switch to scientific notation, so
  erfc(5) shows 1.5374597944280349×10⁻¹² instead of 0.0000000000015375 (bug #38).

Install: download AIcalc.apk below, open it on your Android phone and tap Install.
Updating: install over your current version; history, saved functions and settings are kept.
Requires Android 7.0 or newer. Works completely offline.
