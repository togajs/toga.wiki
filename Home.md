# Toga

## Goal

One place for all project documentation including user guides, developer guides, styleguides, and api documentation for both front and back-end technologies.

## Process

Source code for an entire project will be streamed into documentation, via [Transform Streams](http://nodejs.org/api/stream.html#stream_class_stream_transform), a la [gulp](http://gulpjs.com/).

## Interface

### API

```js
var toga = require('toga');      // Loads toga.

// Primary interface
toga.src(files)                  // Just `require('vinyl-fs').src`.
toga.dest(directory)             // Just `require('vinyl-fs').dest`.
toga.pipe(stream)                // Stream pipe.
toga.parser(name [, options])    // Requires `toga-parser-[name]` and calls with `options`.
toga.formatter(name [, options]) // Requires `toga-formatter-[name]` and calls with `options`.
toga.compiler(name [, options])  // Requires `toga-compiler-[name]` and calls with `options`.

// Fluent interface
toga.read(files)                 // Fluent equivalent of `.src()`.
toga.parse(name [, options])     // Requires `toga-parser-[name]` and calls with `options`.
toga.format(name [, options])    // Requires `toga-formatter-[name]` and calls with `options`.
toga.compile(name [, options])   // Requires `toga-compiler-[name]` and calls with `options`.
toga.write(files)                // Fluent equivalent of `.dest()`.
```

#### Example

```js
var toga = require('toga');
var files = {
    src: [
        './src/docs/**/*.md',
        './src/assets/**/*.css',
        './src/assets/**/*.js'
    ],
    dest: './web/docs'
};

// Pipes (clear, extensible, verbose)
toga.src(files.src)
    .pipe(toga.parser('markdown'))
    .pipe(toga.parser('handlebars'))
    .pipe(toga.parser('css'))
    .pipe(toga.parser('js'))
    .pipe(toga.parser('perl'))
    .pipe(parser())
    .pipe(toga.formatter('google-annotations'))
    .pipe(toga.formatter('markdown'))
    .pipe(formatter())
    .pipe(toga.compiler('pura', { ... }))
    .pipe(toga.dest(files.dest))
    .pipe(compiler({ ... }));

// Fluent (less clear, enforces standards, convenient)
toga.read(files.src)
    .parse('markdown')
    .parse('handlebars')
    .parse('css')
    .parse('js'),
    .parse('perl'),
    .format('google-annotations')
    .format('markdown')
    .compile('pura', { ... })
    .compile(compiler({ ... }))
    .write(files.dest);


// Grunt config (karma-like, magical, name collisions, terse, sucks)
toga: {
    src: files.src,
    dest: files.dest,

    // Loaders
    parsers: ['markdown', 'handlebars', 'css', 'js', 'perl'],
    formatters: ['google-annotations', 'markdown'],
    compilers: ['pura'],

    // Options
    pura: { ... }
}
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
- AST -> Compiler -> AST
  - Visits AST nodes and compiles certain values to new values
- AST -> Generator -> File
  - Consumes file-specific ASTs and generates themed documentation files.
  - Consumes parser-specific data and provides to theme as JSON

## Plugins

- toga-parser-markdown
  - parses front-matter, a la [Jekyll](http://jekyllrb.com/docs/frontmatter/)
  - generates manifest
- toga-parser-css
  - parses cssdoc blocks and generates AST
  - generates manifest, including paths of top-level css files to include in demo iframes
- toga-parser-js
  - parses jsdoc blocks and generates AST
  - generates manifest
- toga-formatter-google-annotations
  - visits `Comment.tags.type` and formats values
- toga-formatter-markdown
  - visits `Comment.description` and `Comment.tags.description` and formats values
- toga-compiler-pura
  - consumes ASTs and generates documentation files for source files
  - consumes manifests and generates navigation trees and searchable json indexes

# Tunic

- Options
  - `extension` _`RegExp`_ - Matches the file extension or extensions which are handled by this parser.
  - `blockIndents` _`RegExp`_ - Matches any leading characters that are valid as DocBlock indentation, such as whitespace or asterisks. Used for normalization.
  - `blockParse` _`RegExp`_ - Matches the content of a DocBlock, where the first capturing group is the content without the start and end comment characters. Used for normalization.
  - `blockSplit` _`RegExp`_ - Splits code and docblocks into alternating chunks.
  - `tagParse` _`RegExp`_ - Matches the various parts of a tag where parts are captured in the following order:
    - 1: `tag`
    - 2: `type`
    - 3: `name`
    - 4: `description`
  - `tagSplit` _`RegExp`_ - Matches characters used to split description and tags from each other.
  - `namedTags` _`Array.<String>`_ - Which tags should be considered "named" tags. Non-named tags will have their name prepended to the description and set to `undefined`.
  - `namespaceSplit` _`RexExp`_ - Splits namespaces.
  - `namespaceTags` _`Object.<String,RegExp>`_ - Which tags should be used to generate navigation trees, and how to split them (eg. `/\b\.\b/` for `.`, or `/\b::\b/` for `::`). The word boundaries (`\b`) are important as it allows splitters to be escaped.

## Specs

### AST

- Root
  - `type` _`String`_ - Always "Tunic".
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
