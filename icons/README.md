# Marrow icons

The [five SVG templates](omarchy/) use Omarchy's background, foreground
and accent. The outline mixes 60% foreground into selection. Capture,
Scratchpad, Inbox and Tag use distinct shapes even on monochrome palettes.

For a private preview, create a fresh output directory and run this from
the repository root with Omarchy's tools on PATH.

```sh
omarchy-theme-set-templates --icons /usr/share/omarchy/themes/retro-82 /absolute/empty/output icons/omarchy
```

For an Omarchy installation, copy the templates to
`~/.config/omarchy/themed/`. The normal theme switch renders them into
`~/.local/state/omarchy/current/theme/`. For the first install, render
the current theme to a fresh directory and copy only the five resulting
SVGs into the current theme directory. Keep the templates in place.
Use absolute Icon paths in the four desktop entries to `marrow-capture.svg`,
`marrow-pad.svg`, `marrow-inbox.svg` and `marrow-tag.svg` there.
Link the scalable hicolor app icon `io.github.phren0logy.MarrowLab.svg`
to the current theme's `marrow.svg`. Launchers may cache the old artwork.
The [text badge](../docs/tray.md) follows the bar's own styling.

Apple packaging uses static Retro 82 renders. The two [Mac sources](mac/)
are 1024-pixel transparent PNGs of Capture and Scratchpad. The
[iPhone catalog](Assets.xcassets/) uses the main mark at 1024 pixels
on an opaque #05182e background. The Blood [packager](../workflow/simulator.blood)
compiles the catalog and merges its icon metadata before signing.
