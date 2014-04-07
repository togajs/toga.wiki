# Process

Source code will be streamed into documentation, via [Transform Streams](http://nodejs.org/api/stream.html#stream_class_stream_transform), a la [gulp](http://gulpjs.com/).

    Source -> Vinyl -> Tunic [-> Tunic...] -> Tailor [-> Tailor...] -> Destination

# Spec

- Source - The original source file.
- Vinyl - Virtual file format.
  - https://github.com/wearefractal/vinyl
- Tunic - DocBlock parser. Adds `tunic` object to Vinyl instances.
  - `extension` _`RegExp`_ - Matches the file extension or extensions which are handled by this parser.
  - `grammar` _`Object.<String,RegExp>`_
    - `blockSplit` _`RegExp`_ - Splits code and docblocks into alternating chunks.
    - `blockParse` _`RegExp`_ - Matches the content of a DocBlock, where the first capturing group is the content without the start and end comment characters. Used for normalization.
    - `indent` _`RegExp`_ - Matches any leading characters that are valid as DocBlock indentation, such as whitespace or asterisks. Used for normalization.
    - `namespaceSplit` - Splits namespace levels.
    - `tagSplit` _`RegExp`_ - Matches characters used to split description and tags from each other.
    - `tagParse` _`RegExp`_ - Matches the various parts of a tag where parts are captured in the following order:
      - 1: tag
      - 2: type
      - 3: name
      - 4: description
  - `directives` _`Object`_
    - `namedTags` _`Array.<String>|RegExp|Function`_ - Which tags should be considered "named" tags. Non-named tags will have their name prepended to the description and set to `undefined`.
    - `namespaceTags` _`Array.<String>|RegExp|Function`_ - Which tags should be used to generate navigation trees.
    - `tagSort` _`Array.<String>|Function`_ - Order in which tags should be sorted in the final output.
  - AST
    - Code
      - `type` _`String`_ - Always "Code".
      - `body` _`String`_
    - DocBlock
      - `type` _`String`_ - Always "DocBlock".
      - `description` _`String`_
      - `tags` _`Array.<Tag>`_
    - Tag
      - `tag` _`String`_
      - `type` _`String`_
      - `name` _`String`_
      - `description` _`String`_
- Tailor - Toga theme. Consumes Tunic ASTs and directives to produce final desired output file or files.
- Destination - Final documentation output file.

# Interface

## CLI

    toga

        -c, --config <file>     Alternate path to configuration. [Default: togafile.js]
        -h, --help              Display this help message.    
        -v, --verbose           Log actions as they happen.
        -V, --version           Display version number.

    toga init [file]

        [file]               Optional file name. [Default: togafile.js]

## API

### Option 1 (Karma-like)

```js
    --- togafile
    module.exports = function(toga) {
        var pura = require('toga-pura-tailor');

        toga.set({
            togafile: 'togafile.js',
            tunics: ['js', 'css', 'php'],
            tailors: ['markdown', pura({ ... })],
            js: { ... }
        });
    };

    --- gulp
    var gulp = require('gulp');
    var toga = require('toga');

    gulp.src('./lib/**/*.*')
        .pipe(toga({ ... })
        .pipe(gulp.dest('./docs'));

    --- grunt
    grunt.initConfig({
        toga: {
            options: { ... },
            lib: {
                src: ['./lib/**/*.*']
                dest: './docs'
            }
        }
    });
```

### Option 2 (Streaming)

```js
    var js = require('toga-js-tunic');
    var css = require('toga-css-tunic');
    var php = require('toga-php-tunic');
    var markdown = require('toga-markdown-tailor');
    var pura = require('toga-pura-tailor');

    gulp.src('./lib/**/*.*')
        .pipe(js({ ... }))
        .pipe(css())
        .pipe(php())
        .pipe(markdown())
        .pipe(pura({ ... }))
        .pipe(gulp.dest('./docs'));
```

### Option 3 (Rework-like)

```js
    --- direct
    var toga = require('toga');
    var pura = require('toga-pura-tailor');

    var documenter = toga({ ... })
        .use('tunic-js')
        .use('tunic-css')
        .use('tunic-php')
        .use('tailor-markdown', { ... })
        .use(pura({ ... }));

    gulp.src('./lib/**/*.*')
        .pipe(documenter)
        .pipe(gulp.dest('./docs'));

    --- plugin
    var toga = require('gulp-toga');
    var pura = require('toga-pura-tailor');

    gulp.src('./lib/**/*.*')
        .pipe(toga(
            'tunic-js',
            'tunic-css',
            'tunic-php',
            ['tailor-markdown', { ... }],
            pura({ ... }),
            { ... }
        ))
        .pipe(gulp.dest('./docs'));
```

# Flow

- File -> Parser -> AST
  - Parses source files and generates file-specific ASTs
  - Manifest of parsed files and provides data on flush
- AST -> Compiler -> AST
  - Visits AST nodes and compiles certain values to new values
- AST -> Generator -> File
  - Consumes file-specific ASTs and generates themed documentation files.
  - Consumes parser-specific data and provides to theme as JSON

## Example

- toga-parser-markdown
  - parses front-matter
  - generates manifest
- toga-parser-css
  - parses cssdoc blocks and generates AST
  - generates manifest, including paths of top-level css files to include in demo iframes
- toga-parser-js
  - parses jsdoc blocks and generates AST
  - generates manifest
- toga-formatter-google-annotations
  - visits AST object `type` keys and formats values
- toga-formatter-markdown
  - visits AST object `description` keys and compiles values
- toga-compiler-pura
  - consumes ASTs and generates documentation files for source files
  - consumes manifests and generates navigation trees and searchable json indexes

