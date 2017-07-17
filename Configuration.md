Pioneer Tree can be configured by passing a configuration object to the **pioneer-tree** component.

```json
{
  "childPropertyName" : "path.to.child", 
  "sortPropertyName" : "sort",
  "collapseAllOnLoad" : true
}
```

## childPropertyName

Tell Pioneer Tree where to find a child collection.

For example...

```json
[
  {
    "path": {
      "to": {
        "child": [
        ]
      }
    }
  }
]
```
... equates to a value of "path.to.child".

### Default

children

## sortPropertyName

If you are tracking a sort index in your base objects, Pioneer Tree will update it accordingly. 

### Default

sort

## collapseAllOnLoad

Set to true if you want to collapse all nodes on component load.

### Default

false
