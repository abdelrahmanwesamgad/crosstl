# CrossTL translation matrix: Metal to HLSL

Measured on commit [`ce186ca`](https://github.com/CrossGL/crosstl/commit/ce186ca111c237fb4735913475111d370bf0879c) at 2026-12-22T22:23:35Z by the [Coverage workflow](https://github.com/CrossGL/crosstl/actions/workflows/coverage.yml). CrossTL translated each native Metal probe whose feature HLSL has too straight to HLSL, and dxc checked the result. It is compile-only. [COVERAGE.md](../COVERAGE.md#translation-matrix) describes the matrix and has every other cell.

Score 99.7 %: 392 supported, 0 refused, 1 wrong, 0 untested.

## Gaps

<details>
<summary>1 gaps: 0 refused, 1 wrong</summary>

Wrong, by cause:

- `object 'Texture2D' is not allowed in builtin template parameters`: `unsized-array-of-textures`

</details>
