# Everything

[The live site](https://eli-w-king.github.io/everything/) is intentionally blank. GitHub Pages serves the root `index.html` from `main`.

## Local preview

On a fresh clone, create `public/` and copy `index.html` into it once. From the project directory, run:

```sh
python3 -m http.server 4420 --bind 127.0.0.1 --directory public
```

Edit `public/index.html` and refresh [localhost:4420](http://localhost:4420/). Git ignores `public/`, so local drafts stay on this machine. To publish a page, copy it to the root `index.html`, review the change, then commit and push to `main`.
