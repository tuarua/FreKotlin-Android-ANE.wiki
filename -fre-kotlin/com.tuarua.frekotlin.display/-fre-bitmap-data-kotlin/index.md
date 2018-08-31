[FreKotlin](../../index.md) / [com.tuarua.frekotlin.display](../index.md) / [FreBitmapDataKotlin](./index.md)

# FreBitmapDataKotlin

`class FreBitmapDataKotlin`

A wrapper for handling FREBitmapData

### Parameters

`value` - the FREBitmapData to create this class from.

`bitmap` - the Bitmap to create this class from.

`swapColors` - swap the colors.

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `FreBitmapDataKotlin()`<br>`FreBitmapDataKotlin(value: `[`FreBitmapDataKotlin`](./index.md)`)`<br>`FreBitmapDataKotlin(value: FREObject)`<br>`FreBitmapDataKotlin(value: FREBitmapData)`<br>`FreBitmapDataKotlin(bitmap: Bitmap, swapColors: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true)` |

### Properties

| Name | Summary |
|---|---|
| [bits32](bits32.md) | `var bits32: `[`ByteBuffer`](http://docs.oracle.com/javase/6/docs/api/java/nio/ByteBuffer.html)`?`<br>A ByteBuffer of the bitmap. |
| [hasAlpha](has-alpha.md) | `var hasAlpha: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>A Bool that indicates whether the bitmap supports per-pixel transparency. This value corresponds to the transparent property of the ActionScript BitmapData class object. If the value is non-zero, then the pixel format is ARGB32. If the value is zero, the pixel format is _RGB32. Whether the value is big endian or little endian depends on the host device. This field is read-only. |
| [height](height.md) | `var height: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>An Int that specifies the height, in pixels, of the bitmap. This value corresponds to the height property of the ActionScript BitmapData class object. This field is read-only. |
| [isInvertedY](is-inverted-y.md) | `var isInvertedY: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>A Bool that indicates the order in which the rows of bitmap data in the image are stored. A non-zero value means that the bottom row of the image appears first in the image data (in other words, the first value in the bits32 array is the first pixel of the last row in the image). A zero value means that the top row of the image appears first in the image data. This field is read-only. |
| [isPremultiplied](is-premultiplied.md) | `var isPremultiplied: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>A Bool that indicates whether the bitmap pixels are stored as premultiplied color values. A true value means the values are premultipled. This field is read-only. |
| [lineStride32](line-stride32.md) | `var lineStride32: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>An Int that specifies the number of UInt values per scanline. This value is typically the same as the width parameter. This field is read-only. |
| [rawValue](raw-value.md) | `var rawValue: FREBitmapData?`<br>the raw FREBitmapData value |
| [width](width.md) | `var width: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>An Int that specifies the width, in pixels, of the bitmap. This value corresponds to the width property of the ActionScript BitmapData class object. This field is read-only. |

### Functions

| Name | Summary |
|---|---|
| [acquire](acquire.md) | `fun acquire(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>See the original [Adobe documentation](https://help.adobe.com/en_US/air/extensions/WS11d1def534ea1be0-67da1176132a8869db6-7ffe.html) |
| [invalidateRect](invalidate-rect.md) | `fun invalidateRect(x: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, y: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, width: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, height: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>See the original [Adobe documentation](https://help.adobe.com/en_US/air/extensions/WS11d1def534ea1be0-67da1176132a8869db6-7ffe.html) |
| [release](release.md) | `fun release(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>See the original [Adobe documentation](https://help.adobe.com/en_US/air/extensions/WS11d1def534ea1be0-67da1176132a8869db6-7ffe.html) |

### Companion Object Functions

| Name | Summary |
|---|---|
| [doSwapColors](do-swap-colors.md) | `fun doSwapColors(inBitmap: Bitmap): Bitmap` |
