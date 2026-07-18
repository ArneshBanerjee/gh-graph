# gh-graph

A standalone GitHub contribution graph you can drop into any website. One
small script, no dependencies, no build step, no API token.

- GitHub-style calendar with month labels, hover tooltips, and a Less→More
  legend
- Optional caption with the last year's total, linked to the profile
- Light, dark, or auto theme (follows `prefers-color-scheme`)
- Falls back to a static chart image if the data API is unreachable
- Scales to its container (SVG), works on mobile

## Quick start

Copy `gh-graph.js` next to your page, then:

```html
<div id="gh-graph"></div>
<script src="gh-graph.js" data-username="YOUR_GITHUB_USERNAME"></script>
```

That's it. See `index.html` in this repo for a working demo — open it
directly in a browser.

## Configuration

Auto-init reads data attributes from the script tag:

```html
<script
    src="gh-graph.js"
    data-username="octocat"
    data-target="#my-container"
    data-theme="dark"
></script>
```

| Attribute       | Default     | Meaning                                    |
| --------------- | ----------- | ------------------------------------------ |
| `data-username` | (required)  | GitHub username to chart                   |
| `data-target`   | `#gh-graph` | CSS selector for the container element     |
| `data-theme`    | `auto`      | `light`, `dark`, or `auto` (system theme)  |

For full control, skip the data attributes and call the API yourself:

```js
GitHubGraph.render({
    username: "octocat",
    target: "#gh-graph",      // selector or element
    theme: "auto",            // "light" | "dark" | "auto"
    colors: ["#eee", "#c6e48b", "#7bc96f", "#239a3b", "#196127"], // optional
    showLegend: true,
    showTotal: true,          // caption line under the graph
    onTotal: function (n) {}, // receives the last-year total
});
```

## Where the data comes from

Contribution counts are fetched client-side from the public
[github-contributions-api](https://github.com/grubersjoe/github-contributions-api)
(`github-contributions-api.jogruber.de`), which scrapes the public profile
page — so no GitHub token is needed and only public contributions are
counted. If that API is down, the widget falls back to a static image from
[ghchart.rshah.org](https://ghchart.rshah.org).

## License

MIT
