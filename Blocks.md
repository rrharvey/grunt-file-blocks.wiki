# Replacement Blocks

Replacement blocks are defined by placing comments into a source file. The comments serve as anchors that define the beginning and end of the block. Two comment styles are supported for HTML and JavaScript/TypeScript files.

## Start Anchor

fileblock:\<template\> \<name\>

__template__: This must match the name of a custom template or one of the supplied templates *js*, *css*, *ref*, or *raw*.

## End Anchor

endfileblock

## HTML Example
```html
<!-- fileblock:js appScripts -->
<!-- endfileblock -->
```

## TypeScript Example
```js
/* fileblock:ref references */
/* endfileblock */
```