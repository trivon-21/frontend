# Airlux styling system

Airlux uses CSS variables for shared colors, spacing, and shadows. The Angular app loads the theme at startup through `ThemeProvider.loadTheme()`.

- `theme.tokens.ts` defines the shared values. Each token becomes a CSS custom property on `:root`, for example `primary-main` becomes `--primary-main`.
- `theme.css.ts` defines shared base styles and classes using those properties.
- `theme.provider.ts` injects the tokens and base stylesheet. Use `updateVariable()` or `updateVariables()` for runtime overrides.
- `index.ts` exports `ThemeProvider` and `TOKENS`.

Use existing variables such as `var(--primary-main)` in component styles. Edit `theme.tokens.ts` for shared values. [Global styles](../../../styles.css) load Tailwind CSS 4 and the Spartan Vega stylesheet.
