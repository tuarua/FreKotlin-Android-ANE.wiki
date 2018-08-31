[FreKotlin](../../index.md) / [com.tuarua.frekotlin.display](../index.md) / [FreBitmapDataKotlin](index.md) / [isInvertedY](./is-inverted-y.md)

# isInvertedY

`var isInvertedY: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)

A Bool that indicates the order in which the rows of bitmap data in the image are stored. A
non-zero value means that the bottom row of the image appears first in the image data (in other words, the first
value in the bits32 array is the first pixel of the last row in the image). A zero value means that the top row of
the image appears first in the image data. This field is read-only.

### Property

`isInvertedY` - A Bool that indicates the order in which the rows of bitmap data in the image are stored. A
non-zero value means that the bottom row of the image appears first in the image data (in other words, the first
value in the bits32 array is the first pixel of the last row in the image). A zero value means that the top row of
the image appears first in the image data. This field is read-only.