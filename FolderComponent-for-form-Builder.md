### FolderComponent

```javascript
const jsonSchema = {
  title: "Batches",
  description: "",
  type: "object",
  required: [],
  properties: {
    firstName: {
      type: "string",
      title: "First name",
      default: "Chuck",
    },
    Topic: {
      type: "string",
      title: "Topic",
      data: {
        ClassName: "elearning_Videos",
        FolderNameField: "VideoName",
        FolderTypeField: "Type",
        FolderTypeValue: "Folder",
        FolderDescription: "VideoDesc",
        ParentFolderField: "ParentFolder",
        FormId: "RG8F6aXq8z",
        Query:
          'where={"AppId":{"__type": "Pointer", "className": "elearning_BuildConfig", "objectId": "#AppId.objectId#"},"ParentFolder":{"$exists":false},"Type":"Folder"}',
      },
    },
    lastName: {
      type: "string",
      title: "Last name",
    },
  },
};

const uiSchema = {
  Topic: {
    "ui:field": "FolderComponent",
  },
};
```
