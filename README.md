# thetran91.github.io

Personal academic website of Xuan-The Tran (Vietnam Maritime University): research, project pages with simulation videos, and publications.

Live site: https://thetran91.github.io

## Structure

- `index.html` — homepage (about, research, news, projects, publications, students, contact)
- `projects/<name>/index.html` — one page per project (layout after the Nerfies template)
- `static/css/site.css` — shared styles
- `static/images/<project>/`, `static/videos/<project>/` — figures, H.264 videos (`teaser.mp4` loops on the homepage cards)

## Add a project

1. Copy `projects/tnm-1/` to `projects/<new-name>/` and edit the text.
2. Put images in `static/images/<new-name>/` and videos in `static/videos/<new-name>/`
   (encode with `ffmpeg -i in.mp4 -c:v libx264 -crf 27 -pix_fmt yuv420p -movflags +faststart -an out.mp4`).
3. Add a card in the Projects section of `index.html`.

## Profile photo

Replace `static/images/profile.svg` with a portrait (e.g. `profile.jpg`) and update the `<img class="avatar">` path in `index.html`.
