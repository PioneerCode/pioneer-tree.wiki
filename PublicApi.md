When Pioneer Tree initializes, it expands the functionality of each node in your tree. 
By way of, you will have access to this expanded functionality through the public api exposed by Pioneer Tree. 

## pioneerTree

To access tree level operations, you need to to add a reference variable to your **pioneer-tree** component. 
For example, you can add `#pt` like so. 

```html
<ul pioneer-tree [configuration]="configuration" [nodes]="nodes" #pt>
```

Inside your parent component, of which houses **pioneer-tree**, grab a reference to your **@ViewChild**.

```javascript
  @ViewChild('pt')
  ptComponent: ViewChild;
```

#### ptComponent.pioneerTree.expandAllNodes()

Expands all nodes in your tree.

#### ptComponent.pioneerTree.collapseAllNodes()

Collapses all nodes in your tree.

#### ptComponent.pioneerTree.collapseAllExpandThisSetActive(node)

1) Collapses all nodes.
2) Expands expands the **node** passed in and all parents up to root level.
3) Sets the **node** to the current tracked and active node.

#### ptComponent.pioneerTree.getRawTree()

Returns your tree minus all expanded functionality. 

#### ptComponent.pioneerTree.getExpandedTree()

Returns your tree with all expanded functionality

## pioneerTree

The `pioneerTree` object is tacked onto your node and can be access by the dot operator like so.

```javascript
node.pioneerTree
```

#### node.pioneerTreeNode.isCollapsed()

Determine if the node is current in a collapsed state. 
In a common context, collapsed means that the node's children are not viewable. 
