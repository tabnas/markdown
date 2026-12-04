# @tabnas/markdown

<!-- tabnas-badges -->
[![npm](https://tabnas.github.io/status/badges/markdown-npm.svg)](https://www.npmjs.com/package/@tabnas/markdown)
[![CI](https://github.com/tabnas/markdown/actions/workflows/ci.yml/badge.svg)](https://github.com/tabnas/markdown/actions/workflows/ci.yml)
[![go](https://tabnas.github.io/status/badges/markdown-go.svg)](https://pkg.go.dev/github.com/tabnas/markdown/go)
[![crates.io](https://tabnas.github.io/status/badges/markdown-crate.svg)](https://crates.io/crates/tabnas-markdown)
[![tabnas standard](https://tabnas.github.io/status/badges/markdown-standard.svg)](https://tabnas.github.io/status/)
<!-- /tabnas-badges -->

A CommonMark parser for the [Tabnas](https://github.com/tabnas/parser) engine.

Docs, guides, the error reference and the playground: **[tabnas.dev](https://tabnas.dev)**.

**This parser is conformant to CommonMark 0.31.2.** All 652 examples pass, across all 26
sections of the spec suite, in all three implementations: TypeScript (canonical), Go and
Rust (ports of it). The suite is vendored in this repository, so the claim is checkable
rather than asserted:

```bash
cd ts && npm run conformance                    # 652/652
cd go && go test -run TestCommonMarkSpec ./...  # 652/652
cd rs && cargo test --test commonmark_test      # 652/652
```

On top of CommonMark it implements **five GFM extensions**: tables, task list items,
autolink literals, strikethrough, and disallowed raw HTML. That is the complete GFM
extension set: 24/24 on the vendored GFM corpus.

The parser itself is engine-free; the Tabnas plugin is wiring around it.

## Two outputs: the AST, and HTML if you ask

**The AST is the primary output.** `parseDocument()` returns a JSON tree and runs nothing
else: no renderer, no extra cost.

```js
import { parseDocument } from '@tabnas/markdown'

const doc = parseDocument('# Hello\n\nHello *world*')

doc.type // => 'document'
doc.children[0] // => { type: 'heading', depth: 1, children: [ { type: 'text', value: 'Hello' } ] }
doc.children[1] // => { type: 'paragraph', children: [ { type: 'text', value: 'Hello ' }, { type: 'emphasis', children: [ { type: 'text', value: 'world' } ] } ] }
```

**Yes, there is an HTML emitter.** It is opt-in, and it is not a side utility: the
CommonMark suite scores HTML output, so the renderer is the instrument that makes the
652/652 claim measurable. Being useful to callers is a consequence of that, not the
motive.

```js
import { toHtml } from '@tabnas/markdown'

toHtml('# Hello\n\nHello *world*') // => '<h1>Hello</h1>\n<p>Hello <em>world</em></p>\n'
```

In Go the same pair is `ParseDocument()` and `ToHTML()`:

```go
opts := tabnasmarkdown.DefaultOptions

doc := tabnasmarkdown.ParseDocument("# Hello\n\nHello *world*", opts)
fmt.Println(doc["type"]) // document

fmt.Print(tabnasmarkdown.ToHTML("# Hello\n\nHello *world*", opts))
// <h1>Hello</h1>
// <p>Hello <em>world</em></p>
```

In Rust it is `parse_document()` and `to_html()`, with the options passed by reference:

```rust
use tabnas_markdown::{parse_document, to_html, Options};

let opts = Options::default();

let doc = parse_document("# Hello\n\nHello *world*", &opts);
assert_eq!(doc.to_json()["type"], "document");

print!("{}", to_html("# Hello\n\nHello *world*", &opts));
// <h1>Hello</h1>
// <p>Hello <em>world</em></p>
```

On a Tabnas engine instance, the plugin's `parse()` returns that same AST:

```js
import { Tabnas } from '@tabnas/parser'
import { Markdown } from '@tabnas/markdown'

const tn = new Tabnas().use(Markdown)

tn.parse('# Hello') // => { type: 'document', children: [ { type: 'heading', depth: 1, children: [ { type: 'text', value: 'Hello' } ] } ] }
```

**The AST keeps references unresolved, as mdast does.** A bracketed label is a
`linkReference` or an `imageReference` naming it, whether or not the document defines it,
and each link reference definition is a `definition` node where it stands, so the tree
of a block depends on nothing after it. `resolveReferences()` gives the tree back with
the references resolved, as CommonMark reads the document: a defined reference as its
link or image, the first definition of a label winning, an undefined one as its source
text, and the definitions gone.

```js
import { parseDocument, resolveReferences } from '@tabnas/markdown'

const doc = parseDocument('[a]\n\n[a]: /u')

doc.children[0].children[0] // => { type: 'linkReference', identifier: 'a', label: 'a', referenceType: 'shortcut', children: [ { type: 'text', value: 'a' } ] }
doc.children[1] // => { type: 'definition', identifier: 'a', label: 'a', url: '/u', title: null }
resolveReferences(doc).children[0].children[0] // => { type: 'link', url: '/u', title: null, children: [ { type: 'text', value: 'a' } ] }
```

In Go it is `ResolveReferences()`, and in Rust `resolve_references()`. A label with no
definition still reads as a reference while the text around it nests, so in five of the
652 CommonMark examples (512, 523, 528, 569, and 571) the resolved tree differs from the
tree CommonMark reads: emphasis that would have crossed the label, or a link whose text
holds it. The HTML output resolves as CommonMark does, and is unchanged.

There is a third output for callers who want to walk or mutate before rendering:
`parseTree()` / `ParseTree()` returns the native CommonMark node tree, which keeps
`sourcepos` / `SourcePos` on block nodes. `renderHTML()` / `RenderHTML()` renders a tree
back to HTML, so parse, transform and render are three separate steps when you need them
to be. See the reference for each runtime.

## A window at a time

The engine parse decides each block as its lines arrive, and the grammar's rules open and
close every node of the AST: a container's rule opens on the line that starts it and
closes on the line that ends it, and a leaf is complete when it closes. Nothing but the
one line matcher reads the source, so the parser `make()` returns (Go `Make()`, Rust
`make()`) declares `lex.window`, and a parse from a reader (`parseReader`) holds the lines
it has not finished with rather than the whole text:

```js
import { make } from '@tabnas/markdown'

const tn = make()

tn.parse('# Hello').children[0].type // => 'heading'
```

The package's manifest, `tabnas.plugin.json`, names three translation parts written in
[alchemy](https://github.com/tabnas/alchemy): `alchemy/transduce.alc`, which turns the
grammar's rule passes into the document's events a block at a time, so a host such as
`dmog translate` streams a Markdown document rather than reading it whole, and the lift
and render that read and write a table's records.

## Install

```bash
# TypeScript (Node >= 24)
npm install @tabnas/markdown @tabnas/parser

# Go (1.24+)
go get github.com/tabnas/markdown/go@latest

# Rust (1.85+)
cargo add tabnas-markdown
```

`@tabnas/parser` is a peer dependency of the npm package. The Go module requires
`github.com/tabnas/parser/go` (the bare engine), and `github.com/tabnas/support/go`
for its tests only. The package itself imports nothing but the engine.

The Rust crate, `tabnas-markdown` in [`rs/`](rs/), runs on the engine crate `tabnas-parser`,
and both are published on crates.io. In this repository the crate is built against a sibling
`parser` checkout by path, which is not how a consumer takes it. See
[`rs/README.md`](rs/README.md) for when your own code needs the engine crate as well.

## What is parsed

**CommonMark 0.31.2, in full.** All 26 sections of the spec suite pass: tabs, backslash
escapes, entity and numeric character references, precedence, thematic breaks, ATX
headings, Setext headings, indented code blocks, fenced code blocks, HTML blocks, link
reference definitions, paragraphs, blank lines, block quotes, list items, lists, inlines,
code spans, emphasis and strong emphasis, links, images, autolinks, raw HTML, hard line
breaks, soft line breaks, textual content.

**All five GFM extensions**, gated together on the `gfm` option (default `true`):

| Extension | TypeScript | Go | Rust |
|---|---|---|---|
| Tables | yes | yes | yes |
| Task list items (`- [x] done`) | yes | yes | yes |
| Autolink literals (bare `www.` / `https://` / `a@b.co`) | yes | yes | yes |
| Strikethrough (`~~text~~`) | yes | yes | yes |
| Disallowed raw HTML (`<script>` → `&lt;script>`) | yes | yes | yes |
| Footnotes | no | no | no |

TypeScript is canonical and the Go and Rust ports follow it; the three are level, and
verified example for example on both outputs. `gfm:false` turns every one of them off, and the
output is then plain CommonMark, byte for byte.

Tables contribute three node types, in mdast's shape: `table`, `tableRow` and
`tableCell`. `align` carries one entry per column, `null` where the delimiter cell had no
colon, and there is no header flag: the first row is the header row, by convention.

```js
import { parseDocument } from '@tabnas/markdown'

const doc = parseDocument('| a | b |\n| :- | -: |\n| 1 | 2 |')

doc.children[0].align // => [ 'left', 'right' ]
doc.children[0].children[0].children[0] // => { type: 'tableCell', children: [ { type: 'text', value: 'a' } ] }
```

Every row has exactly as many cells as `align` has entries: the block phase pads short
rows and truncates long ones. The native tree names the same three nodes `table`,
`table_row` and `table_cell`.

**Footnotes are not implemented.** They are a GitHub product feature, not part of the GFM
spec suite. Because `[^1]` is a valid CommonMark link label, a GitHub-authored footnote
does not error. It silently renders as a broken link:

```js
import { toHtml } from '@tabnas/markdown'

toHtml('Text[^1]\n\n[^1]: note') // => '<p>Text<a href="note">^1</a></p>\n'
```

Nothing outside CommonMark and GFM is implemented either: no math, front matter,
definition lists, heading attributes, admonitions, wiki links, emoji shortcodes,
highlight or sub/superscript. Each would need its own opt-in flag; `gfm` is not going to
grow to mean "everything". One collision is worth knowing about: GFM's single-tilde
strikethrough takes the syntax other dialects use for subscript, so under the default
`gfm:true` a subscript becomes a deletion.

```js
import { toHtml } from '@tabnas/markdown'

toHtml('H~2~O') // => '<p>H<del>2</del>O</p>\n'
```

The only options, in all three runtimes, are `gfm` (default `true`) and `breaks` (default
`false`, which promotes soft line breaks to hard breaks when set). See the reference for
each runtime.

## The HTML is not sanitized

CommonMark passes raw HTML blocks and inline tags through verbatim, by specification, and
so does this renderer:

```js
import { toHtml } from '@tabnas/markdown'

toHtml('<img onerror="alert(1)">') // => '<img onerror="alert(1)">\n'
```

Anything that renders untrusted Markdown needs a sanitizer downstream. GFM's
disallowed-raw-HTML filter neutralises nine tag names and nothing else; it is not a
sanitizer, and it does nothing about attributes or `javascript:` destinations.

## Conformance

**The parser is conformant to CommonMark 0.31.2**, 652/652, all 26 sections, in all
three runtimes. The suite is vendored at [`test/commonmark/spec.json`](test/commonmark/),
so you can check that for yourself rather than take it on trust:

```bash
cd ts && npm run conformance                    # no build step, no engine needed
cd go && go test -run TestCommonMarkSpec -v ./...
cd rs && cargo test --test commonmark_test -- --nocapture
```

All three report 652/652, run with the GFM extensions off, which is what measuring
CommonMark conformance means. GFM deliberately changes the output of nine of those
examples (six raw-HTML, three autolink), so with `gfm: true` the same suite reports
643/652. That is the extensions working, not a conformance failure.

The GFM corpus is vendored the same way, at [`test/gfm/spec.json`](test/gfm/) (24
examples, covering all five extensions):

```bash
cd ts && npm run conformance-gfm
cd go && go test -run TestGFMSpec -v ./...
cd rs && cargo test --test gfm_test gfm_spec -- --nocapture
```

All three report 24/24.

Parity between the runtimes is checked separately: 676 examples (652 CommonMark + 24 GFM)
across 4 option combinations (`gfm` x `breaks`) is 2704 records, with 0 differing ASTs and
0 differing HTML outputs. The 111 shared AST fixtures in [`test/spec/`](test/spec/) also run
in all three, and so do the golden native-tree snapshots in `test/spec/tree/`.

## Changes you may notice

* References stay unresolved in the AST, as mdast keeps them. `[a]` is a `linkReference`
  and `![a]` an `imageReference` (`identifier`, `label`, `referenceType`) even where the
  document does not define `a`, and each definition is a `definition` node where it
  stands. A defined reference was a `link` or an `image` and an undefined one was text;
  `resolveReferences()` gives that tree back. Under `gfm: false`, `- [x] done` is a list
  item whose paragraph holds a `linkReference`, where it held the text `[x] done`.
* A list's `spread` follows its `children`, and a list item's `spread` and `checked`
  follow its `children`, in the order a stream writes them: each is known only once the
  children are read. The values are the same.
* TypeScript has `make()`, as Go has `Make()` and Rust `make()`: the parser this package
  makes, which reads a source a window at a time.
* `spread` on lists and list items now follows mdast semantics. It was previously latched
  by whether the file ended in a newline, so `- a\n- b\n` and `- a\n\n- b\n` produced
  identical output and the field carried no information. It now does.
* Inline raw HTML produces `{ type: 'html', value: '<b>' }` inline nodes. There was
  previously no node type for it and tags leaked into `text`.
* Tables add three public AST node types: `table`, `tableRow` and `tableCell`. Input that
  previously came back as a paragraph of pipe characters is now a `table` node under the
  default `gfm:true`.
* Otherwise the AST is unchanged: the `test/spec/*.tsv` fixtures pass untouched, but for
  the one row whose bracketed label is now a reference.

## Documentation

Documentation follows the [Diátaxis](https://diataxis.fr) framework, one file per
quadrant, per language.

| | TypeScript | Go |
|---|---|---|
| Tutorial (learn) | [ts/doc/tutorial.md](ts/doc/tutorial.md) | [go/doc/tutorial.md](go/doc/tutorial.md) |
| How-to (recipes) | [ts/doc/guide.md](ts/doc/guide.md) | [go/doc/guide.md](go/doc/guide.md) |
| Reference (API + options + AST) | [ts/doc/reference.md](ts/doc/reference.md) | [go/doc/reference.md](go/doc/reference.md) |
| Concepts (how it works) | [ts/doc/concepts.md](ts/doc/concepts.md) | [go/doc/concepts.md](go/doc/concepts.md) |

Per-language hubs: [ts/README.md](ts/README.md) · [go/README.md](go/README.md) ·
[rs/README.md](rs/README.md). The Rust crate has no Diátaxis set of its own yet; its
README covers use, install, and the differences from the TypeScript.

## Repository layout

| Path | Description |
|---|---|
| [`ts/`](ts/) | TypeScript / JavaScript implementation (canonical). |
| [`go/`](go/) | Go port. |
| [`rs/`](rs/) | Rust port, the `tabnas-markdown` crate. Library only. |
| [`test/spec/`](test/spec/) | 111 shared AST fixtures, run by all three runtimes. |
| [`test/commonmark/`](test/commonmark/) | Vendored CommonMark 0.31.2 spec suite (652 examples). |
| [`test/gfm/`](test/gfm/) | Vendored GFM extension corpus (24 examples), run by all three runtimes. |
| [`ts/doc/grammar.svg`](ts/doc/grammar.svg), [`ts/doc/grammar-inline.svg`](ts/doc/grammar-inline.svg) | Railroad diagrams of the LIVE grammar (the block instance's `markdown` and `children` rules and a rule for each node, and the inline instance's twelve-token alphabet), drawn from real plugin instances by [`ts/tools/gen-railroad.mjs`](ts/tools/gen-railroad.mjs). |

> **Rescope note:** this package was previously a CSV-family record parser (copied from
> `@tabnas/csv`). It now parses prose Markdown; record parsing is available via
> [`@tabnas/csv`](https://github.com/tabnas/csv). See `dx-report.md`.

## License

MIT. Copyright (c) Richard Rodger and other contributors.
