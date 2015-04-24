## Introduction

This branch implements the **"Link Contract Shift"**.

This refers to a change to the XDI graph model in which the structure of link contract addresses has changed.

* Before the Link Contract Shift, link contracts used **$to** and **$from** words.
* After the Link Contract Shift, link contracts use **inner roots**.

### Examples

Before the Link Contract Shift:

<pre>
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and/$true/({$from}/$is/[=]!:uuid:1111)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and$or/$true/({$msg}<$secret><$token><$valid>&/&/true)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do$if$and$or/$true/({$msg}<$sig><$valid>&/&/true)
[=]!:uuid:1111$to[=]!:uuid:1111$from$do/$all/
</pre>

After the Link Contract Shift:

<pre>
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$secret&gt;&lt;$token&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and$or/$true/({$msg}&lt;$sig&gt;&lt;$valid&gt;&/&/true))
[=]!:uuid:1111/[=]!:uuid:1111/($do/$all/)
[=]!:uuid:1111/[=]!:uuid:1111/($do$if$and/$true/({$from}/$is/[=]!:uuid:1111))

</pre>

## Status

Merged per [1c1ae72](https://github.com/projectdanube/xdi2/commit/1c1ae72b5b1c56bd825f97b7769967208035e99b) on 30th May 2014 after [snapshot-0.4-pre-link-contract-shift](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.4-pre-link-contract-shift).

Sample deployment before merge: https://server.xdi2.org/pre-link-contract-shift

## Code Migration

The [xdi2.core.features.linkcontracts](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/features/linkcontracts/package-summary.html) package encapsulates most of the functionality affected by the **Link Contract Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).
