Recharts comes with several Axis components that render various elements.

In each chart, one of the axis becomes a special, "Tooltip axis". The selected axis contributes to the behavior of Tooltip (TODO: how exactly does it contribute?).

## How does Recharts select which axis is the special Tooltip axis?

|Chart layout|Tooltip axis|
|-|-|
|`horizontal`|XAxis|
|`vertical`|YAxis|
|`centric`|PolarAngleAxis|
|other (presumably `radial`)|PolarRadiusAxis|

## What if there are multiple axis of a type? Which one becomes the Tooltip axis?

Recharts will roll a die and pick the first one. Which one is the first? Well depends on the axis `id`. The ordering follows the ordering of `for .. in` loop:

> The traversal order, as of modern ECMAScript specification, is well-defined and consistent across implementations. Within each component of the prototype chain, all non-negative integer keys (those that can be array indices) will be traversed first in ascending order by value, then other string keys in ascending chronological order of property creation.

From: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/for...in

There is no way to override this at the moment (but there probably should be if we want to allow multiple tooltips, one for each axis).