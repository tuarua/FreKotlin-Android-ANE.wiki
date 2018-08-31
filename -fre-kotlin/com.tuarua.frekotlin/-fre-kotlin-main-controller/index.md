[FreKotlin](../../index.md) / [com.tuarua.frekotlin](../index.md) / [FreKotlinMainController](./index.md)

# FreKotlinMainController

`interface FreKotlinMainController`

### Properties

| Name | Summary |
|---|---|
| [TAG](-t-a-g.md) | `abstract val TAG: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html) |
| [context](context.md) | `abstract var context: FREContext?` |

### Functions

| Name | Summary |
|---|---|
| [dispatchEvent](dispatch-event.md) | `open fun dispatchEvent(name: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`, value: `[`String`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-string/index.html)`): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Sends an asynchronous event to the ANE |
| [dispose](dispose.md) | `open fun dispose(): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html) |
| [info](info.md) | `open fun info(vararg value: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Sends StatusEvent to our swc with a level of "TRACE" The output string is prefixed with INFO: |
| [trace](trace.md) | `open fun trace(vararg value: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Sends StatusEvent to our swc with a level of "TRACE" |
| [warning](warning.md) | `open fun warning(vararg value: `[`Any`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-any/index.html)`?): `[`Unit`](https://kotlinlang.org/api/latest/jvm/stdlib/kotlin/-unit/index.html)<br>Sends StatusEvent to our swc with a level of "TRACE" The output string is prefixed with WARNING: |
