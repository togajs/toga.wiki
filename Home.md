# Toga

## Goal

One tool and one destination for all project documentation including user guides, developer guides, styleguides, and api documentation for both front and back-end technologies.

## Process

Source code for an entire project will be streamed into documentation, via [Transform Streams](http://nodejs.org/api/stream.html#stream_class_stream_transform), a la [gulp](http://gulpjs.com/).

## Interface

### API

```js
var toga = require('toga');      // Loads toga.

toga.src(files)                  // Just `require('vinyl-fs').src`.
toga.dest(directory)             // Just `require('vinyl-fs').dest`.
toga.join(stream)                // Just `require('multistream')`.
```

#### Example

##### Basic

```js
var toga = require('toga'),
    css = require('toga-css'),
    js = require('toga-js'),
    md = require('toga-markdown'),
    pura = require('toga-pura'),
    config = {
        src: [
            './src/docs/**/*.md',
            './src/assets/**/*.css',
            './src/assets/**/*.js'
        ],
        dest: './web/docs'
    };

toga
    .src(config.src)
    .pipe(css.parser())
    .pipe(js.parser())
    .pipe(md.formatter())
    .pipe(pura.compiler())
    .pipe(toga.dest(config.dest));
```

##### Advanced

```
var toga = require('toga'),
    css = require('toga-css'),
    js = require('toga-js'),
    perl = require('toga-perl'),
    md = require('toga-markdown'),
    sample = require('toga-sample'),
    pod = require('toga-pod'),
    pura = require('toga-pura'),

    config = {
        manual: './src/assets/**/*.md',
        css: './src/assets/**/*.css',
        js: './src/assets/**/*.js',
        perl: './src/docs/**/*.{pl,pm}',
        dest: './web/docs'
    },

    manual = toga
        .src(config.manual)
        .pipe(md.parser())
        .pipe(md.formatter()),

    client = toga
        .src(config.css)
        .pipe(css.parser())
        .pipe(js.parser())
        .pipe(md.formatter())
        .pipe(sample.formatter()),

    server = toga
        .src(config.perl)
        .pipe(perl.parser())
        .pipe(pod.formatter());

toga
    .join(manual, client, server)
    .pipe(pura.compiler())
    .pipe(toga.dest(config.dest));
```

### CLI

```
    toga

        -c, --config <file>   Alternate path to configuration. [Default: togafile.js]
        -h, --help            Display this help message.    
        -v, --verbose         Log actions as they happen.
        -V, --version         Display version number.

    toga init [file]

        [file]                Optional file name. [Default: togafile.js]
```

## Flow

- File -> Parser -> AST
  - Parses source files and generates file-specific ASTs
  - Manifest of parsed files and provides data on flush
- AST -> Formatter -> AST
  - Visits AST nodes and compiles certain values to new values
- AST -> Compiler -> File
  - Consumes file-specific ASTs and generates themed documentation files.
  - Consumes parser-specific data and provides to theme as JSON

## Specs

### AST

- Root
  - `type` _`String`_ - Always "Document".
  - `blocks` _`Array.<Code|Comment>`_
- Code
  - `type` _`String`_ - Always "Code".
  - `body` _`String`_
- Comment
  - `type` _`String`_ - Always "Comment".
  - `description` _`String`_
  - `tags` _`Array.<Tag>`_
- Tag
  - `tag` _`String`_
  - `type` _`String`_
  - `name` _`String`_
  - `description` _`String`_

### Manifest

- Root
  - `title` _`String`_
  - `tree` _`Array.<File>`_
- File
  - `title` _`String`_
  - `path` _`String`_


## Plugins

- toga-css
  - parser()
    - parses cssdoc blocks and generates AST
    - generates manifest, including paths of top-level css files to include in demo iframes
- toga-js
  - parser()
    - parses jsdoc blocks and generates AST
- toga-markdown
  - parser()
    - parses front-matter, a la [Jekyll](http://jekyllrb.com/docs/frontmatter/)
    - parses rest of document as markdown
  - formatter()
    - visits `Comment.description` and `Comment.tags.description` nodes and formats values
- toga-google-annotations
  - formatter()
    - visits `Comment.tags.type` nodes and formats values
- toga-pura
  - compiler()
    - consumes ASTs and generates documentation files for source files
    - consumes manifests and generates navigation trees and searchable json indexes