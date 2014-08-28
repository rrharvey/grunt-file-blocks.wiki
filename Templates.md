The token `${file}` will be replaced with the full path of a file that is matched using a file matching pattern.

### Default Templates

```js
templates: {
  'js': '<script src="${file}"></script>',
  'css': '<link href="${file}" rel="stylesheet" />',
  'ref': '/// <reference path="${file}" />',
  'raw': '${file}'
}
```

### Template Functions
A template function can be used to modify the file name to be inserted.

```js
options: {
 templatesFn: {
      js: function (file) {
        return file.substring(3);
      }
    }
}
```