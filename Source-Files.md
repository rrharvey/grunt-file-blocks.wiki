# Source Files

A source file is one that will be modified by the _grunt-file-blocks_ task. A single file or multiple files may be configured for each Grunt task target.

### Example Configuration
```js
fileblocks: {
  target_one: {
    src: 'index.html',
    dest: 'tmp/index.html',
    blocks: []
  },
  target_two: {
    files: [
      { src: 'index.html', blocks: [] },
      { src: 'login.html', blocks: [] }
    ]
  }
}
```

### Configuration Properties

#### src

Type: `String`

The full path to the source file.

> **Note**: The _grunt-file-blocks_ task assumes that this property specifies an individual file. If a file matching pattern is used that results in multiple matches all but the first file will be ignored.

#### dest (optional)

Type: `String`

The full path to the destination file. If this property is omitted the task will modify the source file in place.

#### blocks

Type: `Object[]`

An array of [[block|Blocks]] configuration objects.

#### options (optional)

Type: `Object`

A object that specifies any of the task [[options|Options]].