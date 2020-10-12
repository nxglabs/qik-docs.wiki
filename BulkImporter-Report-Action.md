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
                    "formId": "3V3h8AlVJJ",
                    "functionName": "fnTestDeal",                    
                    "class": [
                      "crm_Deal"
                    ],
                    "confirmMessage": "Are you sure you want to change"
                  }
```

### Use case I:
   * `formId` and `functionName` is not defined
   * `class` property is array type which contain class name.
   * to insert record in database classes use FIFO policy.
   * we can insert pointer variable row by row (i.e. "crm_CSV" class 1st inserted rows objectId insert in "crm_CSVOther" class 1st row)

### Use case II:
   * `formId` and `functionName` is mandatory if you use case II.
   * use `formId` to open form; these form data send to server side through declared `functionName` value.
   * from server side response insert into excel imported data in every row
   * Server side function such like that:
   * `<a href="https://nxgcreator.s3.ap-south-1.amazonaws.com/Screenshot%20from%202020-10-12%2017-06-44_2020-10-12T11%3A41%3A45.089Z.png">(Server Side fnction code example)</a>
