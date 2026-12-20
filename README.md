# awesome-css

CSS resources and an evaluation exercise.

**Developer preview · MIT**

## Reference shelf

- [developer.mozilla.org/en-US/docs/Web/CSS](https://developer.mozilla.org/en-US/docs/Web/CSS)
- [www.w3.org/Style/CSS](https://www.w3.org/Style/CSS/)
- [caniuse.com](https://caniuse.com/)
- [web.dev/learn/css](https://web.dev/learn/css/)

## Practical comparison

Render long translated text in a product card. Check overflow at 320 pixels and 200 percent zoom.

Compare a container query with a viewport query when the card appears inside a sidebar.

Record both implementations, input fixtures, exact versions and observed results in a pull request. The [resource file](resources.json) is searchable with `python3 check.py keyword`. Checks validate local formatting and README coverage. External availability and versions need separate review.

## Check locally

```sh
python3 check.py
```

See [next steps](ROADMAP.md) and [contribution guidance](CONTRIBUTING.md).
