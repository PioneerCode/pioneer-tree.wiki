## pioneer-tree component

```html
<ul pioneer-tree
  [configuration]="configuration"
  [nodes]="nodes">
  <li pioneer-tree-node
      *ngFor="let node of nodes"
      (nodeDropped)="onNodeDropped($event)"
      [nodeTemplate]="nodeTemplate"
      [repeaterTemplate]="repeaterTemplate" 
      [node]="node">
  </li>
</ul>
```

### nodeTemplate

```html
<ng-template #nodeTemplate let-node>
  <span pioneer-tree-collapse 
    [node]="node">
    <i class="fa"
      [ngClass]="this.node.pioneerTreeNode.isCollapsed() ? 'fa-folder' : 'fa-folder-open'">
    </i>
  </span>
  <span pioneer-tree-handle 
    [node]="node">
    {{node.name}} - {{node.pioneerTreeNode.sortIndex}}
  </span>
</ng-template>
```

### repeaterTemplate

```html
<ng-template #repeaterTemplate let-node>
    <ul pioneer-tree-repeater 
      [nodes]="node.children">
      <li pioneer-tree-node
        *ngFor="let node of node.children"
        (nodeDropped)="onNodeDropped($event)"
        [nodeTemplate]="nodeTemplate"
        [repeaterTemplate]="repeaterTemplate" 
        [node]="node">
      </li>
    </ul>
</ng-template>
```
