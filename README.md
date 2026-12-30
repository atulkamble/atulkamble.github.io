# Atul Kamble | Cloud and DevOps training

[Atul Kamble’s website](https://atulkamble.github.io/) introduces his work as a Cloud Solutions Architect and Microsoft Certified Trainer in Pune, India. Explore hands-on training in Azure, AWS, Linux, Kubernetes, and DevOps.

[Training](https://atulkamble.github.io/#training) · [Work](https://atulkamble.github.io/#work) · [Learning resources](https://atulkamble.github.io/#resources) · [Contact](https://atulkamble.github.io/#contact)

## Preview locally

The site uses HTML, CSS, and vanilla JavaScript. There’s no build step. With Git and Python 3 installed, run the following commands.

```sh
git clone https://github.com/atulkamble/atulkamble.github.io.git
cd atulkamble.github.io
python3 -m http.server 8000 --bind 127.0.0.1
```

Open [the local site](http://127.0.0.1:8000/) in your browser. Refresh after saving changes. Press Ctrl+C in the terminal to stop the server.

## Edit the site

- [index.html](index.html) contains the page content, navigation, and metadata. The script at the bottom controls the mobile menu and updates the footer year.
- [style.css](style.css) defines the typography, colors, and responsive layout.

Before publishing, check the layout at desktop and mobile widths. Open the mobile menu and follow each link to confirm it reaches the intended section.

## Publish

Each push to `main` triggers the [GitHub Pages workflow](.github/workflows/static.yml). You can also run it manually or check deployment logs in [GitHub Actions](https://github.com/atulkamble/atulkamble.github.io/actions/workflows/static.yml).

## License

[MIT](LICENSE)
