# Process

Source code will be streamed into documentation, via [Transform Streams](http://nodejs.org/api/stream.html#stream_class_stream_transform), a la [gulp](http://gulpjs.com/).

    Source -> Vinyl -> Tunic [-> Tunic...] -> Tailor -> Destination

# Spec

- Source - The original source file.
- Vinyl - Virtual file format.
  - https://github.com/wearefractal/vinyl
- Tunic - DocBlock parser.
  - extension `RegExp`
  - grammar `Object.<String,RegExp>`
    - blockSplit `RegExp` - Splits code and docblocks into alternating chunks.
    - blockParse `RegExp` - Matches the content of a DocBlock, where the first capturing group is the content without the start and end comment characters. Used for normalization.
    - indent `RegExp` - Matches any leading characters that are valid as DocBlock indentation, such as whitespace or asterisks. Used for normalization.
    - tagSplit `RegExp` - Matches characters used to split description and tags from each other.
    - tagParse `RegExp` - Matches the various parts of a tag where parts are captured in the following order:
      - 1: tag
      - 2: type
      - 3: name
      - 4: description
  - directives
    - tagOrder `Array.<String>` - Order in which tags should be sorted in the final output.
    - namedTags `Array.<String>|RegExp` - Which tags should be considered "named" tags. Non-named tags will have their name prepended to the description and set to `undefined`.
  - AST
    - Code
      - type `String` - Always "Code".
      - body `String`
    - DocBlock
      - type `String` - Always "DocBlock".
      - description `String`
      - tags `Array.<Tag>`
    - Tag
      - tag `String` 
      - type `String`
      - name `String`
      - description `String`
- Tailor - Toga theme. Consumes Tunic ASTs and directives to produce final desired output file or files.
- Destination - Final documentation output file.