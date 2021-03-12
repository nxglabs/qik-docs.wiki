 
**Add for new text ex: fristname,lastname,middlename.**

"jsonSchema": {
 "FirstName": {
      "type": "string",
      "title": "First Name",
      "maxLength": 50
    },
}
"uiSchema":{
"FirstName": {
    "ui:placeholder": "First Name"
  },
}

**Add website and password:**
"jsonSchema": {
 "Website": {
      "type": "string",
      "title": "Website",
      "maxLength": 50
    },
 "Password": {
      "type": "string",
      "title": "Password",
      "maxLength": 50
    },
}


 "uiSchema":{
"Website": {
    "ui:placeholder": "https://"
  },
  "Password": {
    "ui:placeholder": "Password",
    "ui:widget": "password"
  },
}