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
   * `componentId` and `functionName` is not defined
   * `class` property is array type which contain class name.
   * to insert record in database classes use FIFO policy.
   * we can insert pointer variable row by row (i.e. "crm_CSV" class 1st inserted rows objectId insert in "crm_CSVOther" class 1st row)

### Use case II:
   * `componentId` and `functionName` is mandatory
   * use `componentId` to open form; these form data send to server side through declared `functionName` value.
   * from server side response insert into excel imported data in every row
