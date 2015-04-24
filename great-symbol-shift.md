## Introduction

This branch implements the **"Great Symbol Shift"**.

This refers to a change to the XDI graph model in which context symbols have shifted as follows:

* **@ -> +**
* **+ -> #**
* **# -> @**

### Examples

Before the Great Symbol Shift:

<pre>
@projectdanube=markus[&lt;+email>]&lt;#0>&/&/"myemail1@test.com"
@projectdanube=markus[&lt;+email>]&lt;#1>&/&/"myemail2@test.com"
@projectdanube=markus[&lt;+email>]&lt;#2>&/&/"myemail3@test.com"
</pre>

After the Great Symbol Shift:

<pre>
+projectdanube=markus[&lt;#email>]&lt;@0>&/&/"myemail1@test.com"
+projectdanube=markus[&lt;#email>]&lt;@1>&/&/"myemail2@test.com"
+projectdanube=markus[&lt;#email>]&lt;@2>&/&/"myemail3@test.com"
</pre>

## Status

Merged per [946b5c8](https://github.com/projectdanube/xdi2/commit/946b5c8f8d5e2eb94bfd701ce73a4969012cfa9d) on 4th Apr 2014 into 0.2-SNAPSHOT after [snapshot-0.2-pre-symbol-shift](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.2-pre-symbol-shift).

Sample deployment before merge: https://server.xdi2.org/pre-symbol-shift

## Code Migration

The [xdi2.core.constants](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/constants/package-summary.html) package encapsulates most of the functionality affected by the **Great Symbol Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).
