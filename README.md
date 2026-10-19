# KenSoft organization author site

Static website served by GitHub Pages. To preview it locally, run
`python3 -m http.server 8000` and open `http://localhost:8000`.

## Frontend dependencies

| Library | Version | Upstream |
| --- | --- | --- |
| Bootstrap | 5.3.8 | https://getbootstrap.com/docs/5.3/ |
| Swiper | 14.3.0 | https://swiperjs.com/ |

The compiled CSS, JavaScript bundles and available source maps are vendored in
`static/` from the published npm packages. Bootstrap's JavaScript bundle includes
Popper. License files are in `static/licenses/`.

When updating these files, keep each library's CSS, JavaScript and source maps at
the same version, and update the SHA-384 `integrity` attributes in every HTML page.
Load `custom.css` after the library styles so local overrides take precedence.
