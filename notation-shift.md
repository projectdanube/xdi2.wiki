## Introduction

The **"Notation Shift"** refers to a change to the XDI graph model in which the following rules about inner roots and their serializations change:

* There are no more restrictions on how the source and target of a relational arc may be inside or outside an inner root (previously the source and target of a relational arc had to be inside the same inner root). This affects the structure of all constructs based on inner roots, i.e. messages, link contracts, and policies.
* The XDI DISPLAY "short notation" is abolished.
* The XDI/JSON "normal notation" is abolished.
* The "inner" serialization parameter is abolished.

## Status

Merged per [2224dd1](https://github.com/projectdanube/xdi2/commit/2224dd1c6b5cbfdbd0058928053ffca937fa17f9) on 5th Jul 2014 after [snapshot-0.5-pre-notation-shift](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.5-pre-notation-shift).

Sample deployment: https://server.xdi2.org/pre-notation-shift

## Code Migration

The [XdiInnerRoot](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/features/nodetypes/XdiInnerRoot.html) class encapsulates most of the functionality affected by the **Notation Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).

See [Notation Shift](https://github.com/projectdanube/xdi2-tools/wiki/Notation-Shift) for more information about graph migration.
