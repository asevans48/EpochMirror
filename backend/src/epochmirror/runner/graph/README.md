# runner / graph

## Purpose

Describes any model's structure in a framework-independent form, and gives every component an address.

## Responsibilities

- The model graph: nodes (layers, blocks, operations, trees), connections, and details such as shapes and parameter counts.
- The addressing scheme for layers, parameters and activation points.
- Resolving an address to a node, and listing addresses by pattern.
- Remapping addresses when surgery changes the structure.
- Comparing two graphs to find matching addresses, for cross-model work.
- Marking roles in the graph, such as which nodes form the head.
- A form of the graph the frontend can draw.

## Not responsible for

- Extracting a graph from a framework model. See [frameworks](../frameworks/README.md).
- Holding weights or activations. The graph describes structure only.
- Changing structure. See [surgery](../surgery/README.md).
- Composing graphs into a chain. See [chains](../chains/README.md).

## Depends on

The address definitions in [common](../../common/README.md)

## Requirements

| Id | Phase |
|---|---|
| BLD-3 | 1 |

It underpins every requirement that names an address: RUN-3, RUN-11, INS-1, all of SRG, XMD-2, XMD-3 and CHN-3.

## Open design points

- Address format and stability rules (design question D2).
- How dynamic structure is represented: models whose path depends on the input.
- How repeated use of one layer in a forward pass is addressed.
- How tree ensembles and other non-layered models are represented.

## Status

Not started.
