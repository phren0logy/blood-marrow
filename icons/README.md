# Marrow icons

The [five SVG templates](omarchy/) use Omarchy's background, foreground
and accent. The outline mixes 60% foreground into selection. Capture,
Scratchpad, Inbox and Tag use distinct shapes even on monochrome palettes.

For a private preview, create a fresh output directory and run this from
the repository root with Omarchy's tools on PATH.

```sh
omarchy-theme-set-templates --icons /usr/share/omarchy/themes/retro-82 /absolute/empty/output icons/omarchy
```

Use the absolute path to the rendered `marrow.svg` for Marrow's launcher
in the disposable session. The Capture, Scratchpad, Inbox and Tag variants
illustrate tasks within the same application. Keep the installed theme,
icon directories and desktop entries untouched.
The [text badge](../docs/tray.md) follows the bar's own styling.

Apple packaging uses static Retro 82 renders. The [Mac icon](mac/Marrow.png)
uses the main mark on a 1024-pixel transparent canvas. The
[iPhone catalog](Assets.xcassets/) uses the main mark at 1024 pixels
on an opaque #05182e background. The Blood [packager](../workflow/simulator.blood)
compiles the catalog and merges its icon metadata before signing.
