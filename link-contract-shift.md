## Introduction

The **"Link Contract Shift"** refers to a change to the XDI graph model in which the structure of link contract addresses has changed.

* Before the Link Contract Shift, link contracts used **$to** and **$from** words.
* After the Link Contract Shift, link contracts use **inner roots**.

## Status

Merged per [1c1ae72](https://github.com/projectdanube/xdi2/commit/1c1ae72b5b1c56bd825f97b7769967208035e99b) on 30th May 2014 after [snapshot-0.4-pre-link-contract-shift](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.4-pre-link-contract-shift).

Sample deployment: https://server.xdi2.org/pre-link-contract-shift

## Code Migration

The [xdi2.core.features.linkcontracts](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/features/linkcontracts/package-summary.html) package encapsulates most of the functionality affected by the **Link Contract Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).

See [Link Contract Shift](https://github.com/projectdanube/xdi2-tools/wiki/Link-Contract-Shift) for more information about graph migration.
