# gh-graph

A GitHub contribution graph for your website. One script, no dependencies,
no build step, no API token.

I made this for [my own site](https://arneshbanerjee.github.io) and pulled
it out so anyone can use it.

## Usage

Copy `gh-graph.js` into your project and add:

```html
<div id="gh-graph"></div>
<script src="gh-graph.js" data-username="YOUR_GITHUB_USERNAME"></script>
```

Open `index.html` in this repo to see it working.

You get the usual calendar: month labels, hover tooltips, a Less/More
legend, and a total count below. It's an SVG, so it scales to whatever
container you put it in.

## Options

Set these on the script tag if you need them:

```html
<script
    src="gh-graph.js"
    data-username="octocat"
    data-target="#my-container"
    data-theme="dark"
></script>
```

`data-target` is the element to render into (default `#gh-graph`), and
`data-theme` is `light`, `dark`, or `auto` (default).

`auto` follows the visitor's system theme. If your site is always light
or always dark, set the theme explicitly so the colors match your
background.

If you want more control (custom colors, hiding the legend or the total),
call it from JS instead:

```js
GitHubGraph.render({
    username: "octocat",
    target: "#gh-graph",
    theme: "light",
    colors: ["#eee", "#c6e48b", "#7bc96f", "#239a3b", "#196127"],
    showLegend: false,
    showTotal: false,
});
```

## How it works

The data comes from
[github-contributions-api.jogruber.de](https://github.com/grubersjoe/github-contributions-api),
a public API that reads the contribution calendar off your GitHub profile.
That's why no token is needed, and why only public contributions show up.
If that API is ever down, the widget falls back to a static image from
ghchart.rshah.org.

MIT licensed.
