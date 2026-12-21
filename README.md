# Koshi’s Portfolio

**[View the live portfolio](https://century-portfolio.vercel.app/)**

A small portfolio by Piyush Yadav. The Home page tells a short story with a typewriter introduction and a digital painting in progress. Projects gives you a way to explore Piyush’s web work.

## Take the tour

From the landing page, choose **Meet Piyush** to see the intro and artwork. If reduced motion is enabled, the full introduction appears right away. Choose **Projects** to see the projects below.

![Local Projects page: active Projects tab (1), Time Manager link (2), and Cenno Blog link (3).](docs/images/guide.jpg)

1. **Find your way around.** The highlighted Projects link shows where you are. Choose **Home** in the same navigation to return to the introduction.
2. **See Time Manager’s code.** The Time Manager card links to the public source for the focus timer and to-do app.
3. **Visit Cenno Blog.** The Cenno Blog card opens the live blog and art portfolio.

This screenshot is from a local Chromium run. The red numbers are guide annotations.

## Run locally

Open `index.html` in a desktop browser. If your browser restricts local files, run the following from the repository root with Python 3 installed:

```sh
python -m http.server 8000
```

Then visit [http://localhost:8000](http://localhost:8000). The site uses plain HTML, CSS, and JavaScript and does not need an npm build. Some shared styles load from external CDNs.
