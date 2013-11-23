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