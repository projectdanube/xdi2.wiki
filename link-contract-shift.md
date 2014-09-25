## Introduction

The **"Link Contract Shift"** refers to a change to the XDI graph model in which the structure of link contract addresses has changed.

* Before the Link Contract Shift, link contracts used **$to** and **$from** words.
* After the Link Contract Shift, link contracts use **inner roots**.

## Code Migration

The [xdi2.core.features.linkcontracts](http://projectdanube.github.io/xdi2/apidocs/xdi2/core/features/linkcontracts/package-summary.html) package encapsulates most of the functionality affected by the **Link Contract Shift**.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).
