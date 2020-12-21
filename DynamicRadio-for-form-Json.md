### DynamicRadio (version:1.0.0)


```javascript
// to display dynamic radio button
   
const jsonSchema = {
  "type": "object",
  "properties": {
    "Company": {
      "type": "string",
      "title": "Company",
      "data": {
        "class": "crm_Company",            // to fetch record from class
        "displayKey": "Name",              // to bind name to radio button
        "valueKey": "objectId",            // to bind value to radio button
        "query": "keys=Name",              // to fetch record based on query
        "isPointer": true                  // if true save as pointer and if false save as string value 
      }
    }
  }
}

const uiSchema = {
  Company: {
    "ui:field": "DynamicRadio"
  }
}

```