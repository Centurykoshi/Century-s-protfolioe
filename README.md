# Koshi’s Portfolio

An early, static portfolio by Piyush Yadav. Its main feature is a typewriter introduction that reveals a screenshot of a digital painting in progress.

## Take the tour

![Local portfolio screenshot: Home (1), the animated introduction (2), and Projects (3).](docs/images/guide.jpg)

1. **Open Home.** Start at `index.html` and choose **Home** to reach the introduction.
2. **Watch the introduction.** The text appears a character at a time. When it finishes, the artwork fades in below it. The browser may block the optional typing sound until you interact with the page.
3. **Explore the navigation.** **Projects** opens a separate page, but does not list projects yet. **Passion** is a placeholder: the linked page is not included.

This screenshot is from a local Chromium run of the checked-in site. The red numbers are guide annotations.

## Run locally

Open `index.html` in a desktop browser. If your browser restricts local files, run the following from the repository root with Python 3 installed:

```sh
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). The site uses plain HTML, CSS, and JavaScript and does not need an npm build. Some shared styles load from external CDNs.
