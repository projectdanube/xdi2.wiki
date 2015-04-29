## Introduction

This branch implements the **"No Value Node Shift"**.

This abolishes **value context nodes**. This affects the core graph model, storage, and serialization formats.

### Examples

Graph before the No Value Node Shift:

<pre>
=markus&lt;#name&gt;&amp;/&amp;/"Markus Sabadello"
=markus&lt;#email&gt;&amp;/&amp;/"markus.sabadello@gmail.com"
=markus/#friend/=drummond
</pre>

Graph after the No Value Node Shift:

<pre>
=markus&lt;#name&gt;/&amp;/"Markus Sabadello"
=markus&lt;#email&gt;/&amp;/"markus.sabadello@gmail.com"
=markus/#friend/=drummond
</pre>

## Status

Merged per [eb0bebb](https://github.com/projectdanube/xdi2/commit/eb0bebb706227aea2ddd7fbdb01fd0d5d7c77038) on 21st Apr 2015 after [snapshot-0.7-pre-no-value-node](https://github.com/projectdanube/xdi2/releases/tag/snapshot-0.7-pre-no-value-node).

Sample Deployment before merge: http://server.xdi2.org/pre-no-value-node

## Code Migration

The **XdiValue** class has been removed. The **Literal** class has been renamed to **LiteralNode**. The **ContextNode** and **LiteralNode** classes now share the common **Node** interface. Many other classes related to serialization, graph storage, and messaging have been adapted to these changes.

## Graph Migration

Graphs can be migrated using the [xdi2-tools](https://github.com/projectdanube/xdi2-tools).
