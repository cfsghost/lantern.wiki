Webpack will bundle all of files into only one file, it will cause problems are difficult to debug. The `Source Map` is a way to solve this problem. You can just use `-d` option to make webpack to generate source map files for debugging.

```bash
webpack -d
```