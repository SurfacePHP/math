# SurfacePHP Math

Native TeX formula rendering. Install `surfacephp/math` from a private Composer repository
and rebuild your native app. The package selects the NSH `math`
feature through Composer metadata. It requires a feature-aware SurfacePHP SDK.

```php
use Surface\Math\Math;

Math::formula('equation', 'x^2 + y^2 = z^2');
```

Pass a TeX expression without delimiters. Math::markdown accepts mixed Markdown and formulas.

Use the returned node in your SurfacePHP component tree.
