[FreKotlin](../../index.md) / [com.tuarua.frekotlin](../index.md) / [com.adobe.fre.FREObject](./index.md)

### Extensions for com.adobe.fre.FREObject

| Name | Summary |
|---|---|
| [call](call.md) | `fun FREObject?.call(method: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, vararg args: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`): FREObject?`<br>`fun FREObject?.call(method: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): FREObject?`<br>`fun FREObject?.call(method: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, vararg args: FREObject): FREObject?`<br>Calls the given method on a FREObject |
| [get](get.md) | `operator fun FREObject?.get(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): FREObject?`<br>Gets the named property of a FREObject |
| [hasOwnProperty](has-own-property.md) | `fun FREObject?.hasOwnProperty(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)<br>Indicates whether an object has a specified property defined. |
| [set](set.md) | `operator fun FREObject?.set(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, value: FREObject?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Sets the named property of a FREObject |
| [toColor](to-color.md) | `fun FREObject.toColor(hasAlpha: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)<br>Converts a FREObject of type uint to a Color |
| [toHSV](to-h-s-v.md) | `fun FREObject.toHSV(hasAlpha: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = true): `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)<br>Converts a FREObject of type uint to a HSV Color |
| [toStr](to-str.md) | `fun FREObject?.toStr(suppressStrings: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false): `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [type](type.md) | `var FREObject?.type: `[`FreObjectTypeKotlin`](../-fre-object-type-kotlin/index.md)<br>Returns the type of an FREObject |
