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
      "parent":"CoursePtr",                    // it is optional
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
**Note**
- if you want to show folder list based on parent use parent property. for example if you to show folder as per course wise use following query and json format.
```javascript
   const jsonSchema = {
                "title": "Batches",
                "description": "",
                "type": "object",
                "required": [],
                "properties": {
                "CoursePtr": {
                        "title": "Course",
                        "data": {
                            "class": "elearning_Course",
                            "displayKey": "CourseTitle",
                            "valueKey": "objectId",
                            "query": "where={\"CreatedBy\":{\"__type\": \"Pointer\",\"className\": \"_User\", \"objectId\": 
                                \"#ucerId#\"}}&keys=CourseTitle",
                            "isPointer": true,
                            "helpbody": "",
                            "helplink": ""
                        }
                    },
                   "ParentFolder": {
                        "type": "string",
                        "title": "Folder Name",
                        "parent": "CoursePtr",
                        "data": {
                            "ClassName": "elearning_Videos",
                            "FolderNameField": "VideoName",
                            "FolderTypeField": "Type",
                            "FolderTypeValue": "Folder",
                            "FolderDescription": "VideoDesc",
                            "ParentFolderField": "ParentFolder",
                            "FormId": "RG8F6aXq8z",
                            "Query": "where={\"CoursePtr\":{\"__type\": \"Pointer\", \"className\": \"elearning_Course\", \"objectId\": 
                            \"#objectId#\"},\"Type\":\"Folder\",\"ParentFolder\":{\"$exists\":false}}&order=-createdAt"
                        }
                    }
                }
          };

const uiSchema = {
       "CoursePtr": {
                    "ui:field": "Level1Dropdown"
                },
       "ParentFolder": {
            "ui:field": "FolderComponent"
           },
          };
                 
```