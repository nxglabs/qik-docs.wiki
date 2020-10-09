### `BulkImporter' Report action

```json
    {
    "isBulk": true,
    "isRowLevel": false,
    "actionType": "BulkImporter",
    "icon": "fa fa-upload",
    "btnCss": "btn btn-xs",
    "label": "",
    "componentType": "BulkImporter",
    "componentId": "",
    "functionName": "",
    "class": [
        "crm_CSV",
        "crm_CSVOther"
         ],
    "confirmMessage": "Are you sure you want to change"
    }
```

### Use case I:
   * `componentId` and functionName is not defined
   * `class` property is array type which contain class name.
   * to insert record in database classes use FIFO policy.
   
