[FreKotlin](../../index.md) / [com.tuarua.frekotlin](../index.md) / [FreKotlinContext](./index.md)

# FreKotlinContext

`open class FreKotlinContext : FREContext, `[`TRActivityResultCallback`](../../com.adobe.air/-t-r-activity-result-callback.md)`, `[`TRStateChangeCallback`](../../com.adobe.air/-t-r-state-change-callback.md)

### Constructors

| Name | Summary |
|---|---|
| [&lt;init&gt;](-init-.md) | `FreKotlinContext(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, controller: `[`FreKotlinMainController`](../-fre-kotlin-main-controller/index.md)`, functions: `[`Array`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-array/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`>)` |

### Functions

| Name | Summary |
|---|---|
| [dispose](dispose.md) | `open fun dispose(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [getFunctions](get-functions.md) | `open fun getFunctions(): `[`MutableMap`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin.collections/-mutable-map/index.html)`<`[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, FREFunction>` |
| [onActivityResult](on-activity-result.md) | `open fun onActivityResult(requestCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, resultCode: `[`Int`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-int/index.html)`, intent: Intent): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onActivityStateChanged](on-activity-state-changed.md) | `open fun onActivityStateChanged(activityState: ActivityState): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [onConfigurationChanged](on-configuration-changed.md) | `open fun onConfigurationChanged(configuration: Configuration): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
