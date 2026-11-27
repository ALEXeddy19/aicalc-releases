# AI calc 1.0.1 — exact trigonometry, faster matrices and many fixes

- The degree key now works as expected: sin(30°) = 1/2 and tan(45°) = 1 in both DEG and RAD mode.
  Previously 30° was treated as 30 radians converted to degrees, which gave wrong answers.
- More results can be shown exactly: ln(e) = 1, sin²x + cos²x = 1, sin⁻¹(½) = 30 in DEG mode,
  cos 36° = (1 + √5)/4, tan 15° = 2 − √3 and similar values now switch to their exact form.
- The matrix keys [ ], +Row, −Row, +Col and −Col now sit in a new top row of the number pad, so
  entering and resizing a matrix no longer needs the Matrices tab.
- The Exact/≈ button keeps your choice. One result without an exact form no longer switches every
  later result to decimals.
- Matrix powers and roots (A^p, √A, ∛A, root(A, n)) are 6–20× faster, with full accuracy at every
  precision setting.
- Singular matrices are supported: √A and A^p for p > 0 now work when det(A) = 0, and zeros come out
  exactly zero instead of tiny leftover numbers.
- Fixed wrong results: some real matrices received a complex square root instead of their real
  principal root, and some inputs produced huge meaningless numbers.
- Matrices with no principal root (for example [[0, 1], [0, 0]]) now show a clear explanation instead
  of a convergence error.
- More accurate matrix logarithms and the functions built on them (acos, asin, acosh, atanh, log₁₀,
  matrix powers with a matrix exponent); fixed acos losing the imaginary part of its result.
- At low precision settings, decimals are no longer mistaken for fractions they only resemble.

Install: download AIcalc.apk below, open it on your Android phone and tap Install.
Updating: install over your current version; history, saved functions and settings are kept.
Requires Android 7.0 or newer. Works completely offline.
