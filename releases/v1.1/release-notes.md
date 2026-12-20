- Hold the x key to open the new variable picker: a small card with the letters a to z. Tap a
  letter to insert it, or hold a letter to insert it with a subscript box, such as a₁ or t₂.
- The letters work everywhere x does: solve equations in any letters (`solve(a + b − 3, a − b − 1)`
  gives a = 2, b = 1), integrate with dt or da₁, take partial derivatives in a and b, and so on.
  Letters side by side multiply (`2ab` is 2 × a × b). e and i still mean Euler's number and the
  imaginary unit.
- Products and powers of π and e are exact: π², π²/6, 1/π, √π, ∛(8π) = 2∛π, e², e⁻³, √e,
  π·e², e/π, (πe)³, √2·π, π/√3 = √3π/3, π^π and e^√2 are shown exactly and stay exact through
  ×, ÷, powers, roots, ln and Ans (π³/π = π², e²·e³ = e⁵, 3π² − π² = 2π², ln(e^(2/3)) = 2/3,
  (πi)² = −π²). Answers worked out as decimals are recognised too: solve(x + π²) = −π²,
  solve(x² − π) = √π, ζ(2) = π²/6, ζ(4) = π⁴/90, ζ(6) = π⁶/945, ∫₀^π x dx = π²/2,
  ∫₀^π x⁴ dx = π⁵/5 and the derivative of x³ at π = 3π² (powers of π up to π⁶). Sums of different
  terms, such as π + e or π² + 1, stay decimal.
- Give a variable a value: write just the variable (x, a, z₁…), hold =, and an equals sign
  appears after it. Write the value (`a = 2 + 3`, `x = π/6`, `y = [[1, 2], [3, 4]]`) and press =
  to store it. The variable then has that value in every calculation and function (`2a` = 10,
  `sin(x)` = 1/2), exact forms included, and stored values are kept when you close the app.
  Assigning again replaces the value (`a = a + 1` works). Solve, integrals and functions still
  use the letter as their own variable when they need it.
- See and delete stored variables in the same place as your functions: the f(X) button at the top
  now opens "Functions & variables", with your functions first and then your variables, each shown
  with its value (`a = π²/6`, `b = 0.8414709848`). Delete one with its own button, or clear
  everything with Clear all. The button turns green whenever something is stored.
- Fewer pages to swipe through: the Powers & logs and Special functions pages are now part of
  Core (powers and roots, logarithms, then Γ, erf, ζ, W and the rest, after the usual Core keys).
- The expanded display fits much more on screen: a long expression or a big matrix now shrinks to
  65% of its size to fit whole, and only scrolls, at that small size, when it is
  bigger still.
- A cleaner landscape layout in three columns: the display, the function keys in the middle and
  the number keys on the right. All three panels line up top and bottom with even spacing, and
  the number keys grow to fill their column. The function card always shows whole rows of keys,
  labels have room to breathe, and the result is shown larger.
- The x subscript key has left the Core page; hold x and then hold x in the picker to get x with
  a subscript box.
- Update and announcement notifications: when a new version or notice is out, AI calc shows it
  in your status bar like any other app, with a dot on the app icon, even when the app is closed
  (it checks every few hours). Tap it to open the app and read it. The welcome screen appears
  once more after updating, to explain this and ask for permission to show notifications.
- Announcements and update notices now arrive live: while AI calc is open, a new message appears
  within a few seconds instead of at the next launch. The app keeps one light connection open only
  while it is on screen.
- Fixed: a digit typed right after a subscripted variable joined its subscript (x₁ followed by 2
  was read as x₁₂).
- Fixed: your expression functions now stay saved when you close the app, restart the phone or
  update, just like your variables. Before, they were lost whenever the app closed.
- Fixed: integrals to infinity such as ∫₀^∞ x/(eˣ−1) dx (= π²/6), ∫ 1/cosh(x) dx over the whole
  line (= π) and ∫₀^∞ x⁹/eˣ dx (= 362880) failed with "non-finite value"; they now work.
  Integrals that diverge, such as ∫₀^∞ eˣ dx, now say clearly that they do not converge.
- New: oscillating integrals to infinity, such as ∫₀^∞ sin(x)/x dx (= π/2), ∫₀^∞ sin²(x)/x² dx,
  ∫₀^∞ cos(x)/(1+x²) dx (= π/(2e)), ∫₀^∞ sin(x²) dx and ∫ sin(x)/x dx over the whole line (= π),
  now work instead of stopping at the operation limit. Oscillating integrals that diverge, such as
  ∫₀^∞ sin(x) dx, are refused with a clear message.
- Fixed: a system of equations using a letter that already has a stored value, such as
  solve(a+b−3, a−b−1) after a = 5, failed with "Variable b has no assigned value". It now solves
  for a and b, and the stored a = 5 is kept.
- New: sums and products to infinity, such as ∑_{n=1}^{∞} 1/n² (= π²/6), ∑ (−1)ⁿ/(2n+1) (= π/4),
  ∑ 1/n! (= e) and ∏_{n=2}^{∞} (1 − 1/n²) (= 1/2); a sum can also run from −∞. Series that diverge,
  such as ∑ 1/√n or ∑ (−1)ⁿ, are refused with a clear message.
- Fixed: integrals with a strong singularity at an end or a slowly decaying tail, such as
  ∫₀^∞ e^(−x)/√x dx (= √π), ∫₀^∞ 1/(√x(1+x)) dx (= π), ∫₀¹ 1/x^0.75 dx (= 4) and ∫₁^∞ 1/x^1.5 dx
  (= 2), stopped at the operation limit; they now work.
- Fixed: a nested root could be written two different ways for the same value, so a result
  sometimes looked different when reused through Ans. Each value now has one form, which is often
  shorter, e.g. cos(π/60) shows 2(1+√3)√(5+√5) instead of 2√(20+10√3+4√5+2√15).
- Fixed: Ans and variables holding a decimal came back as a long fraction. After √2, Ans² now
  gives 2 instead of a huge fraction, and a variable set to sin(1) shows 0.8414709848… instead
  of a 30-digit fraction.
- Fixed: floor and ceiling of a square root gave 0 (⌈√1000⌉ now gives 32, ⌊(1+√5)/2⌋ gives 1,
  exactly even when the value is extremely close to a whole number), and the mean deviation of a
  list containing a square root no longer fails.
- Fixed: a mixed partial derivative such as ∂²/∂x∂y of e^(xy) at (0, 0) gave 0 instead of 1, and
  the Hessian there was all zeros.
- Fixed: partial derivatives, gradients, Jacobians, Hessians and differential equations now work
  with letters that hold a stored value. After x = 7, the gradient of xy at (1, 2) is worked out in
  x and y again instead of failing; other stored letters still count as their values.
- Fixed: a power whose base holds more than one term is now drawn with brackets. With e^x + x
  in the base box and 2 as the power, the display showed e^x + x² although (e^x + x)² was
  worked out; it now shows (e^x + x)². The same goes for 2x, −2, 1 + i and fractions, also in
  the history list.
- Polar and exponential forms show more angles exactly: polar(√3 + i) is now
  2(cos(π/6) + i sin(π/6)) instead of a decimal angle, expform(1 + √3i) is 2e^{i(π/3)}, and
  expform(e^{iπ/6}) is e^{i(π/6)}. A modulus of 1 is no longer written as a leading 1.
- A new app icon: the √∞ mark on a calculator screen, with + − × = keys below. With themed icons
  turned on (Android 13 and newer), the icon takes your wallpaper's colours and follows light and
  dark mode.
- Fixed: working out a one-off value in the function editor, such as f(5)=x+3, now keeps the
  expression on screen next to its answer (8) instead of clearing it.
- One-off values in the function editor work with any letters: g(2,3)=x²+y gives 7, and
  h(1,2,3)=a+2b+3c gives 14 (values go to the letters in order, x first). A constant works as a
  value too: f(π)=sin(x) gives 0.
- A whole number or fraction plus a multiple of π or e is exact: (π + 1)/2, 1 − π/4 = (4 − π)/4
  and e − 2 are shown exactly, also through Ans, in matrices and in complex numbers.
- The power keys (x², x³ and xʸ) now take the item just before the cursor as their base, like
  most calculators: type ln(x), press xʸ and you get (ln x)^□ with the cursor in the power; after
  12, x² gives 12². It works for numbers, letters, π, Ans, brackets, functions such as ln, sin or
  log₂, fractions, roots, matrices and earlier powers. One Backspace undoes it and leaves the item
  as it was. With nothing before the cursor the keys start with an empty base, as before.
- Fixed: a system of equations now shows its exact answers instead of long decimals:
  solve(x + y − π, x − y − 1) gives x = (1 + π)/2, y = (−1 + π)/2, and solve(x² + y² − 1, y − x², 1)
  gives x = √(−2 + 2√5)/2, y = (−1 + √5)/2.
- Fixed: an integral can now be taken with respect to any letter. When the cursor is next to the
  variable after d it is underlined; pick a letter from the x key and it replaces it, so dx
  becomes dt, da₁ and so on, and it can be changed again the same way. Backspace puts x back.
  Other keys are typed after the integral and never land on its variable.

Install: download AIcalc.apk below, open it on your Android phone and tap Install.
Updating: install over your current version; history, saved functions, stored variables and settings are kept.
Requires Android 7.0 or newer. Works completely offline.
