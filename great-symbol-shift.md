## Introduction

The **"Great Symbol Shift"** refers to a change to the XDI graph model in which context symbols have changed as follows:

* **@ -> +**
* **+ -> #**
* **# -> @**

## Status

Merged per [946b5c8](https://github.com/projectdanube/xdi2/commit/946b5c8f8d5e2eb94bfd701ce73a4969012cfa9d) on 4th Apr 2014 into 0.2-SNAPSHOT after [snapshot-0.2-pre-symbol-shift](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.2-pre-symbol-shift).

Sample deployment: https://server.xdi2.org/pre-symbol-shift

## Code Migration

The [xdi2.core.constants](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/constants/package-summary.html) package encapsulates most of the functionality affected by the **Great Symbol Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).

See [Great Symbol Shift](https://github.com/projectdanube/xdi2-tools/wiki/Great-Symbol-Shift) for more information about graph migration.
