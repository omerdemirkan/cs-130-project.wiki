[web](../README.md) / [Modules](../modules.md) / client/store/graph

# Module: client/store/graph

## Table of contents

### Type Aliases

- [GraphEdge](client_store_graph.md#graphedge)
- [GraphNode](client_store_graph.md#graphnode)

### Functions

- [processFusekiExpansionQueryResults](client_store_graph.md#processfusekiexpansionqueryresults)
- [useGraphStore](client_store_graph.md#usegraphstore)

## Type Aliases

### GraphEdge

Ƭ **GraphEdge**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `id` | `string` |
| `label` | `string` |
| `source` | `string` |
| `target` | `string` |

#### Defined in

[src/client/store/graph.ts:14](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/client/store/graph.ts#L14)

___

### GraphNode

Ƭ **GraphNode**: `Object`

#### Type declaration

| Name | Type |
| :------ | :------ |
| `fusekiObjectType` | [`FusekiObjectType`](utils_fuseki.md#fusekiobjecttype) |
| `id` | `string` |
| `label` | `string` |

#### Defined in

[src/client/store/graph.ts:8](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/client/store/graph.ts#L8)

## Functions

### processFusekiExpansionQueryResults

▸ **processFusekiExpansionQueryResults**(`«destructured»`): `Object`

#### Parameters

| Name | Type |
| :------ | :------ |
| `«destructured»` | `Object` |
| › `existingEdges?` | [`GraphEdge`](client_store_graph.md#graphedge)[] |
| › `existingNodes?` | [`GraphNode`](client_store_graph.md#graphnode)[] |
| › `fusekiQueryResult` | [`FusekiExpansionQueryResults`](utils_fuseki.md#fusekiexpansionqueryresults) |

#### Returns

`Object`

| Name | Type |
| :------ | :------ |
| `newEdges` | [`GraphEdge`](client_store_graph.md#graphedge)[] |
| `newNodes` | [`GraphNode`](client_store_graph.md#graphnode)[] |

#### Defined in

[src/client/store/graph.ts:51](https://github.com/omerdemirkan/cs-130-project/blob/c363b4d/web/src/client/store/graph.ts#L51)

___

### useGraphStore

▸ **useGraphStore**(): `GraphStoreState`

#### Returns

`GraphStoreState`

#### Defined in

node_modules/zustand/react.d.ts:11

▸ **useGraphStore**<`U`\>(`selector`, `equals?`): `U`

#### Type parameters

| Name |
| :------ |
| `U` |

#### Parameters

| Name | Type |
| :------ | :------ |
| `selector` | (`state`: `GraphStoreState`) => `U` |
| `equals?` | (`a`: `U`, `b`: `U`) => `boolean` |

#### Returns

`U`

#### Defined in

node_modules/zustand/react.d.ts:12
