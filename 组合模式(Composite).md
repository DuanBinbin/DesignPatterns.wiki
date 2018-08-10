# Definition

Composite objects into tree structures to represent part-whole hierarchies.Composite lets clients treat individual objects and compositions of objects uniformly.

将对象以树状结构组合，用以表现部分-全体的层次关系。组合模式让客户端在操作各个对象或组合对象时是一致的。

![img](https://images2015.cnblogs.com/blog/974944/201703/974944-20170312003459311-1568701562.png) 

# Participants

The classes and objects participating in this pattern are:

## Component(组件界面) 

- declares the interface for objects in the composition.
- implements default behavior for the interface common to all classes, as appropriate.
- declares an interface for accessing and managing its child components.
- (optional) defines an interface for accessing a component's parent in the recursive structure, and implements it if that's appropriate.
- 定义树状结构中，每一个节点可以使用的操作方法

## Leaf 

- represents leaf objects in the composition. A leaf has no children.
- defines behavior for primitive objects in the composition.
- 不再包含任何子节点的最终节点
- 实现Component中基本的行为，对于与子节点操作有关的方法可以不实现、也可以提示警告或者弹出例外（Exception）

## Composite(组合节点) 

- defines behavior for components having children.
- stores child components.
- implements child-related operations in the Component interface.
- 即根节点的概念
- 会包含叶节点的对象
- 会实现Component中与子节点操作有关的方法，如Add，Remove，GetChild等

## Client 

- manipulates objects in the composition through the Component interface.

# Structure

# Summarize

## Benefit

## Defect

## Applicable Situations