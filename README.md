# a11yproof-stranger-test

Synthetic test fixture for an independent ("stranger") real-model run of A11yProof.

`index.html` has exactly one planted accessibility violation: the `<html>` element has no `lang` attribute (axe rule `html-has-lang`, WCAG 2 A). Everything else on the page is meant to pass `wcag2a` and `wcag2aa`.

Not a real website. Safe to delete after testing.
