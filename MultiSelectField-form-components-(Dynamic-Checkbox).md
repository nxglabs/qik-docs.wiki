```javascript
   const jsonSchema = {
  title: "MultiselectField form Components",
  description: "",
  type: "object",
  required: [],
  properties: {
    "District_Group": {
                "type": "array",
                "title": "District Group",
                "parent": "State_Group",
                "data": {
                    "class": "loyaltyscheme_GroupMaster",
                    "displayKey": "District_Group",
                    "query": "where={\"State_Group\":\"#coureid#\"}",
                    "isPointer": false
                }
            }
  }
};


const uiSchema = {
  "District_Group": {
            "ui:field": "MultiSelectField"
        }
};
```
 
   