### FolderComponent

```javascript
const jsonSchema = {
  "title": "Batches",
  "description": "",
  "type": "object",
  "required": [],
  "properties": {
    "ParentFolder": {
      "type": "string",
      "title": "Topic",
      "data": {
        "ClassName": "elearning_Videos",      // to insert pointer class
        "FolderNameField": "VideoName",      // mapping with VideoName with FolderName
        "FolderTypeField": "Type",           // mapping with FolderTypeField with type of folder 
        "FolderTypeValue": "Folder",        // set FolderTypeField = FolderTypeValue 
        "FolderDescription": "VideoDesc",    // mapping FolderDescription with description column
        "ParentFolderField": "ParentFolder", //Pointer Column name
        "FormId": "RG8F6aXq8z",                // to create a new folder form
        "Query":
          'where={"AppId":{"__type": "Pointer", "className": "elearning_BuildConfig", "objectId": "#AppId.objectId#"},"ParentFolder":{"$exists":false},"Type":"Folder"}'
      }
    }
  }
};

const uiSchema = {
  "ParentFolder": {
    "ui:field": "FolderComponent"
  },
};
```
