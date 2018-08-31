[FreKotlin](../index.md) / [com.tuarua.frekotlin](./index.md)

## Package com.tuarua.frekotlin

### Types

| Name | Summary |
|---|---|
| [BuildConfig](-build-config/index.md) | `class BuildConfig`<br>`class BuildConfig` |
| [FreByteArrayKotlin](-fre-byte-array-kotlin/index.md) | `class FreByteArrayKotlin`<br>A wrapper for handling FREByteArray |
| [FreKotlinContext](-fre-kotlin-context/index.md) | `open class FreKotlinContext : FREContext, `[`TRActivityResultCallback`](../com.adobe.air/-t-r-activity-result-callback.md)`, `[`TRStateChangeCallback`](../com.adobe.air/-t-r-state-change-callback.md) |
| [FreKotlinController](-fre-kotlin-controller/index.md) | `interface FreKotlinController` |
| [FreKotlinLogger](-fre-kotlin-logger/index.md) | `object FreKotlinLogger` |
| [FreKotlinMainController](-fre-kotlin-main-controller/index.md) | `interface FreKotlinMainController` |
| [FreObjectTypeKotlin](-fre-object-type-kotlin/index.md) | `enum class FreObjectTypeKotlin` |
| [R](-r/index.md) | `class R`<br>`class R` |

### Exceptions

| Name | Summary |
|---|---|
| [FreException](-fre-exception/index.md) | `open class FreException : `[`Exception`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-exception/index.html) |

### Type Aliases

| Name | Summary |
|---|---|
| [FREArgv](-f-r-e-argv.md) | `typealias FREArgv = `[`ArrayList`](http://docs.oracle.com/javase/6/docs/api/java/util/ArrayList.html)`<FREObject>`<br>Alias for param in fun |

### Extensions for External Classes

| Name | Summary |
|---|---|
| [com.adobe.fre.FREArray](com.adobe.fre.-f-r-e-array/index.md) |  |
| [com.adobe.fre.FREObject](com.adobe.fre.-f-r-e-object/index.md) |  |
| [java.util.Date](java.util.-date/index.md) |  |
| [kotlin.Boolean](kotlin.-boolean/index.md) |  |
| [kotlin.BooleanArray](kotlin.-boolean-array/index.md) |  |
| [kotlin.ByteArray](kotlin.-byte-array/index.md) |  |
| [kotlin.Double](kotlin.-double/index.md) |  |
| [kotlin.DoubleArray](kotlin.-double-array/index.md) |  |
| [kotlin.Float](kotlin.-float/index.md) |  |
| [kotlin.Int](kotlin.-int/index.md) |  |
| [kotlin.IntArray](kotlin.-int-array/index.md) |  |
| [kotlin.Long](kotlin.-long/index.md) |  |
| [kotlin.Short](kotlin.-short/index.md) |  |
| [kotlin.String](kotlin.-string/index.md) |  |
| [kotlin.collections.List](kotlin.collections.-list/index.md) |  |

### Functions

| Name | Summary |
|---|---|
| [Boolean](-boolean.md) | `fun Boolean(freObject: FREObject?): `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)`?`<br>Converts a FREObject to a Boolean |
| [BooleanArray](-boolean-array.md) | `fun BooleanArray(freArray: FREArray?): `[`BooleanArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean-array/index.html)<br>Converts a FREArray to a BooleanArray`fun BooleanArray(freObject: FREObject?): `[`BooleanArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean-array/index.html)<br>Converts a FREObject to a BooleanArray |
| [ByteArray](-byte-array.md) | `fun ByteArray(freObject: FREObject?): `[`ByteArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-byte-array/index.html)`?`<br>converts a FREObject of type ByteArray to a ByteArray |
| [Date](-date.md) | `fun Date(freObject: FREObject?): `[`Date`](http://docs.oracle.com/javase/6/docs/api/java/util/Date.html)`?`<br>Converts a FREObject to a Date |
| [Double](-double.md) | `fun Double(freObject: FREObject?): `[`Double`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double/index.html)`?`<br>Converts a FREObject to a Double |
| [DoubleArray](-double-array.md) | `fun DoubleArray(freArray: FREArray?): `[`DoubleArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double-array/index.html)<br>`fun DoubleArray(freObject: FREObject?): `[`DoubleArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double-array/index.html)<br>Converts a FREArray to a DoubleArray |
| [FREArray](-f-r-e-array.md) | `fun FREArray(freObject: FREObject): FREArray`<br>`fun FREArray(value: `[`IntArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int-array/index.html)`): FREArray?`<br>`fun FREArray(value: `[`LongArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long-array/index.html)`): FREArray?`<br>`fun FREArray(value: `[`DoubleArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-double-array/index.html)`): FREArray?`<br>`fun FREArray(value: `[`BooleanArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean-array/index.html)`): FREArray?`<br>`fun FREArray(value: `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>): FREArray?`<br>`fun FREArray(className: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, length: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)` = 0, fixed: `[`Boolean`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-boolean/index.html)` = false): FREArray?`<br>Creates a [FREArray](#). |
| [FREObject](-f-r-e-object.md) | `fun FREObject(className: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, vararg args: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?): FREObject?`<br>Creates a FREObject |
| [Float](-float.md) | `fun Float(freObject: FREObject?): `[`Float`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-float/index.html)`?`<br>Converts a FREObject to a Float |
| [FreArgException](-fre-arg-exception.md) | `fun FreArgException(functionName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, stackTrace: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`StackTraceElement`](http://docs.oracle.com/javase/6/docs/api/java/lang/StackTraceElement.html)`> = arrayOf()): FREObject?`<br>returns an ANEError stating which function has not received enough parameters |
| [FreConversionException](-fre-conversion-exception.md) | `fun FreConversionException(variableName: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, stackTrace: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`StackTraceElement`](http://docs.oracle.com/javase/6/docs/api/java/lang/StackTraceElement.html)`> = arrayOf()): FREObject?`<br>returns an ANEError stating which variable could not be converted |
| [Int](-int.md) | `fun Int(freObject: FREObject?): `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`?`<br>Converts a FREObject to a Int |
| [IntArray](-int-array.md) | `fun IntArray(freArray: FREArray?): `[`IntArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int-array/index.html)<br>Converts a FREArray to an IntArray`fun IntArray(freObject: FREObject?): `[`IntArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int-array/index.html)<br>Converts a FREObject to an IntArray |
| [List](-list.md) | `fun <String> List(freArray: FREArray?): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`String`](-list.md#String)`>`<br>Converts a FREArray to an List`fun <String> List(freObject: FREObject?): `[`List`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-list/index.html)`<`[`String`](-list.md#String)`>`<br>Converts a FREObject to an List |
| [Long](-long.md) | `fun Long(freObject: FREObject?): `[`Long`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long/index.html)`?`<br>Converts a FREObject to a Long |
| [LongArray](-long-array.md) | `fun LongArray(freArray: FREArray?): `[`LongArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long-array/index.html)<br>Converts a FREArray to a LongArray`fun LongArray(freObject: FREObject?): `[`LongArray`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-long-array/index.html)`?`<br>Converts a FREObject to an LongArray |
| [Map](-map.md) | `fun <String, Any> Map(freObject: FREObject?): `[`Map`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-map/index.html)`<`[`String`](-map.md#String)`, `[`Any`](-map.md#Any)`>?`<br>Converts a FREObject to a Map&lt;String, Any&gt; |
| [String](-string.md) | `fun String(freObject: FREObject?): `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`?`<br>Converts a FREObject to a String |
| [guard](guard.md) | `fun <T> `[`T`](guard.md#T)`.guard(block: `[`T`](guard.md#T)`.() -> `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)`): `[`T`](guard.md#T) |
