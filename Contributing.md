# Contributing

The code lives at [github.com/n1th1n-19/charcoal](https://github.com/n1th1n-19/charcoal). Report problems on the [issue tracker](https://github.com/n1th1n-19/charcoal/issues).

## Before opening a pull request

Run the same checks as CI:

```sh
npm ci
npm run check
npm run build
```

CI runs these on every pull request and every push to `main`.

## Guidelines

- Keep image processing in `lib/pipeline.ts` free of DOM APIs, so it runs in Node tests.
- The pipeline mirrors OpenCV and Pillow behavior exactly. If you change a stage, keep `npm run check` passing, including the CLAHE golden cases.
- Interface and visual changes follow the rules in `designed.md`, with values in `tokens.json`.
- If you change the art in `public/loader.webp`, regenerate it yourself. It does not update on its own.
- Commit messages in the history use prefixes such as `feat:`, `fix:`, `perf:`, `refactor:`, `docs:` and `ci:`.

## License

The project is licensed under the Apache License 2.0. If you redistribute the code or build on it, keep the attribution in `NOTICE`.
