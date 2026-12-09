`cv-preview.jpg` is the rasterised first page of `../Resume.pdf`, used as the CV
tile preview. An inline `<object>` PDF was unreliable — a plugin paints its own
grey viewer ground, and iOS Safari does not render one inline at all.

Regenerate it whenever Resume.pdf changes:

    magick -density 150 "Resume.pdf[0]" -background white -alpha remove -alpha off \
      -resize 900x -quality 82 static/cv-preview.jpg

The icons (`favicon.ico`, `favicon-256.png`, `apple-touch-icon.png`) are
`logo.svg` in flat grey (#808080) on a transparent ground. To regenerate:

    magick -background none -density 1228.8 static/logo.svg \
      -fill "#808080" -colorize 100 -resize 256x256 -depth 8 static/favicon-256.png
    magick static/favicon-256.png -resize 180x180 static/apple-touch-icon.png
    magick static/favicon-256.png -define icon:auto-resize=48,32,16 static/favicon.ico

`augustus_logo.svg` redraws the augustus.com favicon (48px at most) as a vector:
the same #0031F5 square, at the same proportions, on white.
