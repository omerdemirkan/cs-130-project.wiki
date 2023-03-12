[web](../README.md) / [Modules](../modules.md) / utils/fuseki

# Module: utils/fuseki

## Table of contents

### Classes

- [FusekiService](../classes/utils_fuseki.FusekiService.md)

### Interfaces

- [FusekiQueryResult](../interfaces/utils_fuseki.FusekiQueryResult.md)

### Type Aliases

- [FusekiExpansionQueryBindings](utils_fuseki.md#fusekiexpansionquerybindings)
- [FusekiExpansionQueryResults](utils_fuseki.md#fusekiexpansionqueryresults)
- [FusekiObjectType](utils_fuseki.md#fusekiobjecttype)
- [FusekiQueryBinding](utils_fuseki.md#fusekiquerybinding)
- [FusekiQueryBindings](utils_fuseki.md#fusekiquerybindings)

## Type Aliases

### FusekiExpansionQueryBindings

Ƭ **FusekiExpansionQueryBindings**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `object` | [`FusekiQueryBinding`](utils_fuseki.md#fusekiquerybinding) |
| `predicate` | [`FusekiQueryBinding`](utils_fuseki.md#fusekiquerybinding) |
| `subject` | [`FusekiQueryBinding`](utils_fuseki.md#fusekiquerybinding) |

#### Defined in

[src/utils/fuseki.ts:366](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/utils/fuseki.ts#L366)

___

### FusekiExpansionQueryResults

Ƭ **FusekiExpansionQueryResults**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `head` | { `vars`: `string`[]  } |
| `head.vars` | `string`[] |
| `results` | { `bindings`: [`FusekiExpansionQueryBindings`](utils_fuseki.md#fusekiexpansionquerybindings)[]  } |
| `results.bindings` | [`FusekiExpansionQueryBindings`](utils_fuseki.md#fusekiexpansionquerybindings)[] |

#### Defined in

[src/utils/fuseki.ts:372](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/utils/fuseki.ts#L372)

___

### FusekiObjectType

Ƭ **FusekiObjectType**: ``"bnode"`` \| ``"literal"`` \| ``"uri"``

#### Defined in

[src/utils/fuseki.ts:364](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/utils/fuseki.ts#L364)

___

### FusekiQueryBinding

Ƭ **FusekiQueryBinding**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `datatype?` | `string` |
| `type` | [`FusekiObjectType`](utils_fuseki.md#fusekiobjecttype) |
| `value` | `string` |

#### Defined in

[src/utils/fuseki.ts:358](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/utils/fuseki.ts#L358)

___

### FusekiQueryBindings

Ƭ **FusekiQueryBindings**: `Object`

#### Index signature

▪ [key: `string`]: [`FusekiQueryBinding`](utils_fuseki.md#fusekiquerybinding)

#### Defined in

[src/utils/fuseki.ts:354](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/utils/fuseki.ts#L354)
