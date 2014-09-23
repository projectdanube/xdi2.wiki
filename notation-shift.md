## Introduction

The **"Notation Shift"** refers to a change to the XDI graph model in which the following rules about inner roots and their serializations change:

* There are no more restrictions on how the source and target of a relational arc may be inside or outside an inner root (previously the source and target of a relational arc had to be inside the same inner root). This affects the structure of all constructs based on inner roots, i.e. messages, link contracts, and policies.
* The XDI DISPLAY "short notation" is abolished.
* The XDI/JSON "normal notation" is abolished.
* The "inner" serialization parameter is abolished.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).
