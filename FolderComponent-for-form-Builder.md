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
        "ClassName": "elearning_Videos",
        "FolderNameField": "VideoName",
        "FolderTypeField": "Type",
        "FolderTypeValue": "Folder",
        "FolderDescription": "VideoDesc",
        "ParentFolderField": "ParentFolder",
        "FormId": "RG8F6aXq8z",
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
