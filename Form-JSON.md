### Form JSON Format

```jsonc
{
  "objectId": "RJAGFZvh0j",
  "jsonSchema": {
    "title": "Qcheckimportvideos",
    "description": "",
    "type": "object",
    "required": [
      "VideoName",
      "VideoDesc",
      "VideoUrl",
      "VideoPaidType",
      "CoursePtr",
      "SubjectsPtr",
      "AppId",
      "VideoDuration"
    ],
    "properties": {
      "VideoName": {
        "type": "string",
        "title": "Name"
      },
      "VideoDesc": {
        "type": "string",
        "title": "Desc"
      },
      "VideoLogo": {
        "type": "string",
        "title": "Logo",
        "filetypes": "",
        "fileSize": "1000",
        "exactSize": "",
        "width": "",
        "helpbody": "",
        "helplink": ""
      },
      "VideoUrl": {
        "type": "string",
        "title": "Video Url Id"
      },
      "VideoDuration": {
        "type": "number",
        "title": "Duration in sec"
      },
      "Type": {
        "type": "string",
        "title": "Type",
        "enum": [
          "Video",
          "Session",
          "Interactive",
          "Hlss3"
        ],
        "enumNames": [
          "Video",
          "Session",
          "Interactive",
          "Hlss3"
        ],
        "default": "Video"
      },
      "CoursePtr": {
        "title": "Course",
        "data": {
          "class": "elearning_Course",
          "displayKey": "CourseTitle",
          "valueKey": "objectId",
          "query": "where={\"CreatedBy\":{\"__type\": \"Pointer\",\"className\": \"_User\", \"objectId\": \"#ucerId#\"}}&keys=CourseTitle",
          "isPointer": true,
          "helpbody": "",
          "helplink": ""
        }
      },
      "SubjectsPtr": {
        "parent": "CoursePtr",
        "title": "Subject",
        "data": {
          "class": "elearning_Subjects",
          "displayKey": "SubjectName",
          "valueKey": "objectId",
          "query": "where={\"CoursePtr\": {\"__type\": \"Pointer\",\"className\": \"elearning_Course\",\"objectId\": \"#corese#\"}}&keys=SubjectName",
          "isPointer": true,
          "helpbody": "",
          "helplink": ""
        }
      },
      "StartDateTime": {
        "type": "string",
        "title": "",
        "format": "date"
      },
      "AppId": {
        "data": {
          "valueKey": "AppId",
          "isPointer": false
        }
      },
      "Link": {
        "type": "string",
        "title": "Link",
        "filetypes": [
          "pdf",
          "jpeg",
          "jpg",
          "png"
        ],
        "maxfilesizeKB": 20000,
        "helpbody": "",
        "directuploadtos3": false,
        "helplink": ""
      },
      "Topic": {
        "parent": "SubjectsPtr",
        "type": "string",
        "title": "Topic",
        "data": {
          "class": "elearning_Subjects",
          "displayKey": "Topics",
          "valueKey": "Topics",
          "query": "where={\"objectId\": \"#SubjectsPtr#\"}&keys=Topics",
          "isPointer": false,
          "helpbody": "",
          "helplink": ""
        }
      },
      "HtmlEditor": {
        "type": "string",
        "title": "Html Editor",
        "component": "HtmlEditor",
        "placeholder": "Html Editor",
        "helpbody": "<p>This is a <br> paragraph with a line break.</p>",
        "helplink": ""
      },
      "Currency": {
        "type": "number",
        "title": "Currency",
        "defaultcurrency": "INR",
        "component": "CurrencyInput",
        "helpbody": "<p>This is a <br> paragraph with a line break.</p>",
        "helplink": "",
        "placeholder": "₹ 1,000",
        "allowDecimals": true,
        "decimalsLimit": 2,
        "maxlength": 7,
        "currencyColumn": "Column_Name"
      },
      "FirstName": {
        "title": "Suggestion",
        "type": "string",
        "component": "AutoSuggest",
        "class": "crm_Users",
        "valueKey": "objectId",
        "displayKey": "FirstName",
        "placeholder": "Select First Name",
        "isPointer": true,
        "query": "keys=FirstName",
        "helpbody": "<p>This is a <br> paragraph with a line break.</p>",
        "helplink": ""
      },
      "mobile": {
        "title": "Phone",
        "type": "string",
        "component": "MobileNumber",
        "defaultcountry": "in"
      },
      "capitalise": {
        "title": "Uppercase Letter",
        "type": "string",
        "component": "AutoCapitalise"
      },
      "Percentage": {
        "title": "Percent sign",
        "type": "number",
        "component": "ShowPercentSign"
      },
      "GeoLocation": {
        "title": "GeoLocation",
        "type": "string",
        "component": "CurrentLoction"
      }
    }
  },
  "uiSchema": {
    "VideoLogo": {
      "ui:field": "ImageUpload"
    },
    "HtmlEditor": {
      "ui:field": "AdvanceTextBox"
    },
    "Currency": {
      "ui:field": "AdvanceTextBox"
    },
    "FirstName": {
      "ui:field": "AdvanceTextBox"
    },
    "mobile": {
      "ui:field": "AdvanceTextBox"
    },
    "capitalise": {
      "ui:field": "AdvanceTextBox"
    },
    "Percentage": {
      "ui:field": "AdvanceTextBox"
    },
    "GeoLocation": {
      "ui:field": "AdvanceTextBox"
    },
    "Type": {
      "ui:widget": "select",
      "ui:disabled": true
    },
    "CoursePtr": {
      "ui:field": "Level1Dropdown"
    },
    "Link": {
      "ui:field": "FileUpload"
    },
    "SubjectsPtr": {
      "ui:field": "Level2Dropdown"
    },
    "AppId": {
      "ui:field": "HiddenField"
    },
    "Topic": {
      "ui:field": "Level3Dropdown"
    },
    "StartDateTime": {
      "ui:widget": "hidden"
    },
    "ui:field": "layout",
    "ui:layout": [
      {
        "VideoName": {
          "md": 4
        },
        "VideoDesc": {
          "md": 4
        },
        "VideoLogo": {
          "md": 4
        }
      },
      {
        "VideoUrl": {
          "md": 4
        },
        "VideoDuration": {
          "md": 4
        },
        "Type": {
          "md": 4
        }
      },
      {
        "VideoPaidType": {
          "md": 4
        },
        "CoursePtr": {
          "md": 4
        },
        "SubjectsPtr": {
          "md": 4
        }
      },
      {
        "Topic": {
          "md": 4
        },
        "StartDateTime": {
          "md": 1
        },
        "AppId": {
          "md": 1
        }
      }
    ]
  },
  "userSchema": {
        "name": "$First_name",
        "username": "$Username",
        "email": "$Email_id",
        "password": "$Mob_no",
        "phone": "$Mob_no",
        "role": "elearning_Customer"
      },
  "restrict_form_entry": {
    "enable_captcha": false,
    "allow_one_entry_per_ip_address": false,
    "allow_one_entry_per_user": false,
    "enable_geo_fence": false
  },
  "restrict_form_access": {
    "entryCount": ""
  },
  "email_template": {
    "from": "",
    "to": "",
    "subject": "",
    "message": ""
  },
  "buttons": {
    "add": {
      "submitText": "Submit",
      "resetText": "Reset"
    },
    "edit": {
      "submitText": "Update",
      "cancelText": "Cancel"
    }
  },
  "appId": {
    "__type": "Pointer",
    "className": "w_appinfo",
    "objectId": "0bXjOn8jba"
  },
  "formACL": {
    "*": {
      "read": true,
      "write": true
    },
    "#currentUser#": {
      "read": true,
      "write": true
    }
  },
  "class": "elearning_Videos",
  "description": "",
  "success_message": "Success!",
  "form_permission": "private",
  "success_redirect": "",
  "redirect_id": "",
  "isRegisterForm": false,
  "liveValidate": false,
  "noValidate": false,
  "validFunction": "ZnVuY3Rpb24gdmFsaWRhdGUoZm9ybURhdGEsIGVycm9ycykgeyBpZiAoZm9ybURhdGEucGFzczEgIT09IGZvcm1EYXRhLnBhc3MyKSB7IGVycm9ycy5wYXNzMi5hZGRFcnJvcignUGFzc3dvcmRzIGRvbid0IG1hdGNoJyk7IH0gcmV0dXJuIGVycm9yczsgfQ==",
  "help": {
 "htmlbody": "<p>You can add course material for specific video under specific course. You can add PDFs, Images in jpg, jpeg, png format and ppt files.\n</p>"
}
}
```

<details>
<summary>ImageUpload</summary>
<p>

```javascript
const JSONSchema= {
 "ProfilePic": {
   "type": "string",
   "title": "Profile Pic",
   "filetypes": ["jpg","png"],       // optional. You can set here uploading image file type validatation
   "fileSize": "1000",              // optional. You can set here maximum image file size validation
   "exactSize": {                   // optional. you can set validation for exact height and width image 
    "width": 220,
    "height": 220
    },
    "width": "",                  // optional. validation for image width
    "helpbody": "",               // optional. to display help text
    "helplink": ""                // optional. to help text link
   }
}

const UISchema ={
 "ProfilePic": {
   "ui:field": "ImageUpload"
  }
}
```

</p>