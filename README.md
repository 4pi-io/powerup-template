# 4Pi power-up template

A working [4Pi](https://4pi.io) power-up to start from. It captures the page's title and
the text you've selected, for you to keep.

1. Press **Use this template** to make your own copy.
2. Edit the five files at the root: `POWERUP.md` (give it your own `id`, `name` and
   `author`), `panel.html`, `panel.css`, `page.js` and `logo.svg`.
3. Push. GitHub checks your files with the same rules 4Pi uses and, if they pass, zips
   them. Download the zip from the run's **Artifacts** and add it in a pane's power-up
   area.

To check and zip on your own computer instead:

```sh
python3 -m pip install pyyaml
python3 scripts/check_powerup.py . my-powerup.zip
```

Only the power-up's own files go in the zip; this README, the licence and the
`scripts` and `.github` folders stay out.

The [power-ups guide](https://github.com/4pi-io/powerups) has the format, the limits and
everything your script can call.

Licensed under the [Apache License 2.0](LICENSE): make it yours.
