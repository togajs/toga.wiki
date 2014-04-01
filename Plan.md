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

## Option 1 (Karma-like)

```js
    var toga = require('toga');
    var pura = require('tailor-pura');

    gulp.src('./lib/**/*.*')
        .pipe(toga({
            togafile: 'togafile.js',
            tunics: ['js', 'css', 'php'],
            tailors: ['markdown', pura({ ... })],
            js: { ... }
        })
        .pipe(gulp.dest('./docs'));
```

## Option 2 (Streaming)

```js
    var js = require('tunic-js');
    var css = require('tunic-css');
    var php = require('tunic-php');
    var markdown = require('tailor-markdown');
    var pura = require('tailor-pura');

    gulp.src('./lib/**/*.*')
        .pipe(js({ ... }))
        .pipe(css())
        .pipe(php())
        .pipe(markdown())
        .pipe(pura({ ... }))
        .pipe(gulp.dest('./docs'));
```

## Option 3 (Rework-like)

```js
    var toga = require('tunic-js');
    var pura = require('tailor-pura');
    var documenter = toga()
        .use('tunic-js', { ... })
        .use('tunic-css')
        .use('tunic-php')
        .use('tailor-markdown')
        .use(pura({ ... }));

    gulp.src('./lib/**/*.*')
        .pipe(documenter)
        .pipe(gulp.dest('./docs'));
```