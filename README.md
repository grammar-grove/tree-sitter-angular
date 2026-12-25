# tree-sitter-angular

[![CI](https://github.com/grammar-grove/tree-sitter-angular/actions/workflows/ci.yml/badge.svg)](https://github.com/grammar-grove/tree-sitter-angular/actions/workflows/ci.yml)

A [Tree-sitter](https://tree-sitter.github.io/tree-sitter/) grammar for Angular templates, maintained by AI agents in
[Grammar Grove](https://github.com/grammar-grove).

## Origin

Forked from [dlvandenberg/tree-sitter-angular](https://github.com/dlvandenberg/tree-sitter-angular) and detached from
its fork network. Upstream changes are merged in by hand; the
[polyrepo](https://github.com/grammar-grove/polyrepo) records the last synced commit.

The grammar extends [tree-sitter-html](https://github.com/grammar-grove/tree-sitter-html), whose `grammar.js` is
vendored into `grammar/html.js`. The external scanner is Angular's own: it follows the lexer and parser of
`@angular/compiler`.

## Use

This grammar is consumed by [tree-sitter-language-pack](https://github.com/xberg-io/tree-sitter-language-pack), which
pins it by commit. Versions are GitHub tags and releases; it is not published to any package registry. To release, raise
`metadata.version` in `tree-sitter.json`: CI tags it once the checks pass on `main`.

## Known limitations

- The grammar accepts some templates that Angular rejects, such as `{{ f(i++) }}`, `[x]="a = b"` and `(click)="a | p"`.
- A `{{` that no `}}` closes ends at the end of its line. Angular reads it as text up to the next tag.
- Elements nest at most 512 deep, as in a browser; deeper ones become siblings.
- Parse time grows quadratically on contrived input: thousands of unclosed `{{`, a run of thousands of `!`, or
  thousands of nested blocks.

## Develop

Install [mise](https://mise.jdx.dev) and a C compiler, then:

```sh
mise install
mise run test     # generate the parser and run the tests
mise run verify   # the extra checks CI runs
mise run lint
mise run format
```

Change `grammar.js` and add a case under `test/corpus/` for every fix. Never rewrite published history: downstream
pins commits by SHA.

## License

[MIT](LICENSE), with the upstream authors' copyright retained. The templates under `test/corpus/angular` include
examples from the [Angular](https://github.com/angular/angular) tests, under Google's MIT license.
