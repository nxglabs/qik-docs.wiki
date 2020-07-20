Report JSON Format
```yaml
{
  "rpTitle": "videos",
  "rpDescription": "",
  "rpType": "List",
  "bgColor": "#fff",
  "allowExcelExport": true,
  "isFilterCollapsible": true,
  "showSerialNos": true,
  "allowSelectAll": false,
  "VerticalViewOnMobile": false,
  "rows": [
    {
      "type": "HeaderPanel",
      "columns": [
        {
          "colxs": "8",
          "colmd": "11",
          "collg": "11",
          "colsm": "8",
          "widget": {
            "type": "HeaderTag",
            "bgcolor": "#fff",
            "label": "Edit/Delete videos",
            "description": "",
            "data": null
          }
        },
        {
          "colxs": "4",
          "colmd": "1",
          "collg": "1",
          "colsm": "4",
          "widget": {
            "type": "CreateButton",
            "bgcolor": "#fff",
            "icon": "fa fa-plus",
            "className": "btn btn-info btn-xs",
            "label": "Add",
            "description": "",
            "data": [
              {
                "formid": "3aHPTyGq6T"
              }
            ]
          }
        }
      ]
    },
    {
      "type": "FilterPanel",
      "columns": [
        {
          "colxs": "",
          "colmd": "",
          "collg": "",
          "widget": {
            "type": "CriteriaField",
            "filter": [
              {
                "whereCondition": {
                  "CreatedBy": {
                    "__type": "Pointer",
                    "className": "_User",
                    "objectId": "#ucerId#"
                  },
                  "#$or": [
                    {
                      "Type": {
                        "#$exists": false
                      }
                    },
                    {
                      "Type": "Video"
                    }
                  ]
                },
                "aggregateKey": []
              }
            ]
          }
        },
        {
          "colxs": "12",
          "colmd": "3",
          "collg": "3",
          "widget": {
            "type": "TextBox",
            "id": "TextBox3964",
            "dataType": "String",
            "bgColor": "#ffffff",
            "inputType": "MobileNumber/AutoCapitalise",
            "defaultcountry": "in",
            "minLength": 1,
            "maxLength": 10,
            "label": "Name",
            "description": "",
            "displayKey": "",
            "valueKey": "VideoName",
            "filter": [
              {
                "whereCondition": {
                  "VideoName": {
                    "#$regex": "#userid#",
                    "#$options": "i"
                  }
                },
                "aggregateKey": ""
              }
            ],
            "placeholder": ""
          }
        },
        {
          "colxs": "12",
          "colmd": "3",
          "collg": "3",
          "widget": {
            "type": "DropDown",
            "id": "DropDown3397",
            "dataType": "String",
            "bgColor": "bg-b-green",
            "label": "Course",
            "description": "",
            "displayKey": "CourseTitle",
            "valueKey": "objectId",
            "data": [
              {
                "class": "elearning_Course",
                "whereCondition": {
                  "CreatedBy": {
                    "__type": "Pointer",
                    "className": "_User",
                    "objectId": "#ucerId#"
                  }
                },
                "keys": [
                  "CourseTitle"
                ]
              }
            ],
            "filter": [
              {
                "class": "elearning_Videos",
                "whereCondition": {
                  "CoursePtr": {
                    "__type": "Pointer",
                    "className": "elearning_Course",
                    "objectId": "#searchptr#"
                  }
                },
                "aggregateKey": ""
              }
            ],
            "placeholder": ""
          }
        },
        {
          "colxs": "12",
          "colmd": "3",
          "collg": "3",
          "widget": {
            "type": "StaticDropdown",
            "id": "DropDown3395",
            "dataType": "String",
            "bgColor": "bg-b-green",
            "label": "Type",
            "description": "",
            "displayKey": "name",
            "valueKey": "value",
            "data": [
              {
                "name": "Free",
                "value": "Free"
              },
              {
                "name": "Paid",
                "value": "Paid"
              }
            ],
            "filter": [
              {
                "whereCondition": {
                  "VideoPaidType": "#VideoPaidType#"
                },
                "aggregateKey": ""
              }
            ],
            "placeholder": ""
          }
        },
{
                            "colxs": "12",
                            "colmd": "3",
                            "collg": "3",
                            "widget": {
                                "type": "FromDate",
                                "id": "formdate1",
                                "bgColor": "",
                                "label": "From Date",
                                "description": "",
                                "defaultValue": "#today#/#yesterday#/#fotm#/#folm#/#foty#/#foly#/#fotfy#/#folfy#/#fotq#/#folq#/#7daysbefore#",
                                "valueKey": "Sale_Date",
                                "filter": [
                                    {
                                        "query": "Sale_Date"
                                    }
                                ]
                            }
                        },
                        {
                            "colxs": "12",
                            "colmd": "3",
                            "collg": "3",
                            "widget": {
                                "type": "ToDate",
                                "id": "todate1",
                                "bgColor": "",
                                "label": "To Date",
                                "description": "",
                                "defaultValue": "#today#/#yesterday#/#fotm#/#folm#/#foty#/#foly#/#fotfy#/#folfy#/#fotq#/#folq#/#7daysbefore#",
                                "valueKey": "Sale_Date",
                                "filter": [
                                    {
                                        "query": "Sale_Date",
                                        "aggregateKey": ""
                                    }
                                ]
                            }
                        },
        {
          "colxs": "12",
          "colmd": "2",
          "collg": "2",
          "widget": {
            "type": "Button",
            "icon": "fa fa-plus",
            "className": "btn btn-info",
            "label": "Search",
            "description": "",
            "filter": [
              {
                "class": "elearning_Videos",
                "whereCondition": {
                  "CreatedBy": {
                    "__type": "Pointer",
                    "className": "_User",
                    "objectId": "#ucerId#"
                  }
                },
                "keys": [
                  "CoursePtr.CourseTitle",
                  "SubjectsPtr.SubjectName",
                  "VideoName",
                  "VideoPaidType",
                  "VideoLogo",
                  "VideoUrl",
                  ""
                ]
              }
            ]
          }
        }
      ]
    },
    {
      "type": "BodyPanel",
      "columns": [
        {
          "colxs": "12",
          "colmd": "12",
          "collg": "12",
          "widget": {
            "type": "table",
            "columns": [
              {
                "displayName": "User Name",
                "columnName": "#Title #Name",
                "alignment": "center",
                "format": "",
                "round": "",
                "fontsize": 12,
                "bold": null,
                "italic": null,
                "bgcolor": "",
                "fontcolor": ""
              },
              {
                "displayName": "Startdatetime",
                "columnName": "Startdatetime",
                "alignment": "left",
                "format": "mmddyy",
                "round": "",
                "bgcolor": "",
                "fontcolor": ""
              },
              {
                "displayName": "Price",
                "columnName": "Price",
                "alignment": "right",
                "format": "INR",
                "round": "",
                "bgcolor": "",
                "fontcolor": ""
              },
              {
                "displayName": "EmailOptOut",
                "columnName": "EmailOptOut",
                "alignment": "center",
                "format": "boolean",
                "round": "",
                "displayValue": {
                  "true": "Active",
                  "false": "In-active"
                },
                "fontsize": 12,
                "bold": null,
                "italic": null,
                "bgcolor": "",
                "fontcolor": ""
              },
              {
                "displayName": "Course",
                "columnName": "CoursePtr.CourseTitle",
                 "alignment": "center",
                "format": "",
                "round": "",
                "fontsize": 12,
                "bold": null,
                "italic": null,
                "bgcolor": "",
                "fontcolor": ""
              },
              {
                "displayName": "Logo",
                "columnName": "VideoLogo",
                "alignment": "center",
                "format": "image",
                "round": "",
                "bgcolor": "",
                "fontcolor": "",
                 "bold": null,
                "italic": null
              },
              {
                "displayName": "ColOther",
                "columnName": "ColOther",
                "alignment": "center",
                "format": "onedecimal/twodecimal/percent/USD/12hrtime/mmddyy/string",
                "round": "",
                "bgcolor": "",
                "fontcolor": "",
                 "bold": null,
                "italic": null
              }
              
            ],
            "actions": [
              {
                "label": "",
                "icon": "fa fa-pencil",
                "btnCss": "btn btn-success btn-xs",
                "actionType": "Edit",
                "data": [
                  {
                    "formId": "3aHPTyGq6T",
                    "class": "elearning_Videos"
                  }
                ]
              },
              {
                "isBulk": false,
                "isRowLevel": true,
                "label": "",
                "icon": "fa fa-trash",
                "btnCss": "btn btn-danger btn-xs",
                "actionType": "Delete",
                "data": [
                  {
                    "class": "elearning_Videos"
                  }
                ]
              },
              {
                "isBulk": false,
                "isRowLevel": true,
                "actionType": "UIAction",
                "label": "Build apk",
                "componentType": "edit",
                "componentId": "T9l3lSGkaH",
                "functionName": "BuildAppConfig",
                "icon": "fa fa-money",
                "btnCss": "btn btn-primary btn-xs",
                "modalWidth": "100",
                "modalHeight": "100",
                "class": "elearning_BuildConfig",
                "confirmMessage": "Are you sure to trigger apk?"
              },
              {
                "isBulk": false,
                "isRowLevel": true,
                "actionType": "UpdateColumnValue",
                "fieldName": "EmailOptOut",
                "class": "crm_Contact",
                "values": [
                  {
                    "value": "true",
                    "label": "Yes",
                    "btnCss": null,
                    "icon": null,
                    "confirmMessage": null
                  },
                  {
                    "value": "false",
                    "label": "No",
                    "btnCss": "btn btn-info btn-xs",
                    "icon": "fa fa-square-o",
                    "confirmMessage": ""
                  }
                ]
              },
              {
                "label": null,
                "icon": "fa fa-eye",
                "btnCss": "btn btn-info btn-xs",
                "actionType": "Detail",
                "data": [
                  {
                    "viewId": "aDtUH4wITH",
                    "class": "crm_Contact"
                  }
                ]
              },
              {
                "label": null,
                "icon": "fa fa-eye",
                "btnCss": "btn btn-info btn-xs",
                "actionType": "View",
                "data": [
                  {
                    "formId": "K1bdJtyUc7",
                    "class": "elearning_BuildConfig"
                  }
                ]
              },
              {
                "isBulk": false,
                "isRowLevel": true,
                "label": "",
                "icon": "fa fa-trash",
                "btnCss": "btn btn-danger btn-xs",
                "actionType": "CustomFunctions",
                "functionName": "fn_deleteredeem",
                "class": "",
                "confirmMessage": "Are you sure you want to delete this record."
              }
            ],
            "aggregaterow": [
              {
                "aggregaterowlabel": "Fee Balance",
                "alignment": "left",
                "fontsize": "18",
                "bold": true,
                "italic": false,
                "bgcolor": "",
                "fontcolor": "",
                "values": [
                  {
                    "columnno": 11,
                    "aggregationType": "total",
                    "aggregateKey": "BalanceFees",
                    "defaultAggregateQuery": "{\"condition\":\"match={'CreatedBy':'#currentUserId#'}&group={'objectId':'BranchId','total':{'$sum':'$BalanceFees'}}\",\"className\":\"careerhub_TblStudent\"}"
                  }
                ]
              }
            ],
            "settings": [],
            "pagination": {
              "currentPage": 1,
              "recordsPerPage": 10,
              "upperPageBound": 5,
              "lowerPageBound": 0,
              "isPrevBtnActive": false,
              "isNextBtnActive": false,
              "pageBound": 5
            },
            "bgColor": "#FF5370",
            "label": "",
            "description": "",
            "data": [
              {
                "class": "elearning_Videos",
                "whereCondition": {
                  "CreatedBy": {
                    "__type": "Pointer",
                    "className": "_User",
                    "objectId": "#ucerId#"
                  },
                  "#$or": [
                    {
                      "Type": {
                        "#$exists": false
                      }
                    },
                    {
                      "Type": "Video"
                    }
                  ]
                },
                "keys": [
                  "CoursePtr.CourseTitle",
                  "SubjectsPtr.SubjectName",
                  "VideoName",
                  "VideoPaidType",
                  "VideoLogo",
                  "VideoUrl"
                ]
              }
            ]
          }
        }
      ]
    }
  ]
}
```
<br/>
Descriptions
<br/>
<b>allowExcelExport :</b> - used to allow or not allow excel export functionality.value should be true/false. <br/>
<b>isFilterCollapsible :</b>- used to show or hide filter row. value should be true/false. <br/>
<b>showSerialNos :</b> - used to show or hide serial numbers on row level. value should be true/false. <br>
<b>allowSelectAll :</b> - used to show or hide checkbox on row level. Value should be true/false. <br/>
<b>VerticalViewOnMobile :+1: </b> - used to display or not display vertical view on Mobile. value should be true or false. <br/>
<b>row:</b> array of type and columns object. <br/>
type : 1. HeaderPanel  2. FilterPanel  3. BodyPanel
<br/>
1. <b>HeaderPanel:</b> It is used to display title of report and add button to add record. <br>
  In HeaderPanel sub widget - HeaderTag and CreateButton <br/>
a. HeaderTag : Heading of the report <br/>
b. CreateButton : To Add new record display button based on their widget properties such as label, icon, className, etc...<br>
 In data --> formId - to display form in modal<br>

2. <b>FilterPanel</b>: used to filter records as per selected values. Filters option as follows:<br/>
<ul>
<li> TextBox </li>
<li> DropDown </li>
<li> StaticDropdown </li>
<li>FormDate</li>
<li>ToDate</li>
</ul>
<br/>

<b>TextBox</b>: used to filter data as per input values. <br>
id - it is mandatory and unique.<br>
dataType - String/Boolean/Number<br>
inputType - it is optional property. value - MobileNumber / AutoCapitalise. <br>
      * MobileNumber - used for mobile number search validation. if you use MobileNumber than defaultcountry is mandatory.<br>
      * AutoCapitalise - used for input value display in Uppercase Letter.<br>

valueKey - it is mandatory. it used to create search condition query.<br>
filter - it is mandatory. It used to create search textbox criteria query. In whereCondition object start with and end with # replace with extended class property value.<br>

aggregateKey - it is optional.it is used for group total depends on textbox search criteria.<br>
<hr>
2.<b> DropDown</b>: used to to create drop down list.<br>
id - it is mandatory and unique. <br>
dataType - String/Number/Boolean <br>
displayKey - to display name on dropdown <br>
valueKey - to search value for dropdown. <br>
data - to bind data to dropdown depends on data whereCondition object and class. It binds value to the drop down list depends on displaykey and valuekey property. And keys array to bind with whereCondition to find particular column. <br>

filter - to create search query depends on selected value. Selected value replace with start and end with # value and create search query.<br>
<hr>
3. <b>StaticDropdown </b>: used to create static dropdown list. <br>
id - it is mandatory and unique. <br>
datatype - String/Number/Boolean <br>
data - to bind and display list options use name and value property. name property bind with displaykey value and value property bind with valuekey property. <br>
filter - to create search query depends on selected value and selected value replace with start and end with # when datatype is String & number and if datatype is Boolean it  replace with 0. <br>
<hr>
3. <b>CriteriaField </b>: default search query for Filter.
<hr>
4.<b>FormDate</b> : to create between date query it create from date query depends on valueKey.<br><hr>
5. <b> ToDate </b>: to create between date query it create to date query depands on valuekey. filter is used to merge from date and to date value and it create search query. aggregateKey is used to create group total query. <br/><hr>
6. <b>Button </b>:  To create main query <hr>
<br>
3. <b>BodyPanel<b>: To display body of report.<br>
<b>type</b>:BodyPanel widget contains two types. <br> a. table <br/> b.kanban <br>

<b> columns </b>: array of display column format. this array contain following properties:<br>
a. displayName - to display heading of column name <br>
b. columnName - to access field data from object e.g. "Email". To merge no. of column in single column use # prefix with column name e.g. "#FirstName #LastName". To get pointer value use period symbol in column name e.g. "UserId.Name".<br>
c.alignment - to align text in cell use left/right/center <br>
d. format - to display column data in special format e.g. image,ddmmyy,etc. <br>
<table>
<tr>
<th>To display image format</th>
<td>image</td>
<td>"format":"image"</td>
</tr>
<tr>
<th>To display ddmmyy format</th>
<td>ddmmyy</td>
<td>"format":"ddmmyy"</td>
</tr>
<tr>
<th>To display mmddyy</th>
<td>mmddyy</td>
<td>"format":"mmddyy"</td>
</tr>
<tr>
<th>To display Indian currency</th>
<td>INR</td>
<td>"format":"INR"</td>
</tr>
<tr>
<th>To display USA currency</th>
<td>USD</td>
<td>"format":"USD"</td>
</tr>
<tr>
<th>To display two decimal number</th>
<td>twodecimal</td>
<td>"format":"twodecimal"</td>
</tr>
<tr>
<th>To display one decimal number</th>
<td>onedecimal</td>
<td>"format":"onedecimal"</td>
</tr>
<tr>
<th>To display percent number</th>
<td>percent</td>
<td>"format":"percent"</td>
</tr>
<tr>
<th>To display 12 hr time</th>
<td>12hrtime</td>
<td>"format":"12hrtime"</td>
</tr>
<tr>
<th>To display boolean value in meaning full text</th>
<td>boolean <br>
"displayValue":{"true":"Paid","false":"Free"}
</td>
<td>"format":"boolean" <br>
"displayValue":{"true":"Paid","false":"Free"}
</td>
</tr>
</table>
e. fontsize,bold,italic,bgcolor,fontcolor - these properties used for font styles. <br>

<b> actions </b>: actions array used to perform report row level or bulk actions. <br>
<table>
<tr>
<th>
 View Actions - to display view report  
</th>
<td>
                         {
                                "label": "View",
                                "icon": "fa fa-eye",
                                "btnCss": "btn btn-success btn-xs",
                                "actionType": "Detail",
                                "data": [
                                    {
                                        "viewId": "vF79cnwFjW",
                                        "class": "crm_Contact"
                                    }
                                ]
                            } 
</td>
<td>
  actionType - "Detail" <br>
  viewId - objectId of viewDetails.
</td>
</tr>
<tr>
<th> Edit - To edit row level data use Edit actionType. </th>
<td>
                         {
                                "label": "Edit",
                                "icon": "fa fa-pencil",
                                "btnCss": "btn btn-success btn-xs",
                                "actionType": "Edit",
                                "data": [
                                    {
                                        "formId": "vF79cnwFjW",
                                        "class": "crm_Contact"
                                    }
                                ]
                            } 
</td>
<td>
actionType - Edit <br>
formId -  objectId of form to edit data,<br>
class - to get data from class to edit and save
</td>
</tr>
<tr>
<th>
Delete - to delete row level data from class
</th>
<td>
                      {
                                "isBulk": false,
                                "isRowLevel": true,
                                "label": "Delete",
                                "icon": "fa fa-trash",
                                "btnCss": "btn btn-danger btn-xs",
                                "actionType": "Delete",
                                "data": [
                                    {
                                        "class": "crm_Contact"
                                    }
                                ]
                            }
</td>
<td>
actionType - 'Delete' <br/>
class - to delete record from this class
</td>
</tr>
<tr>
<th>
UIAction - to perform row/bulk level ui action
</th>
<td>
{
                                        "isBulk": true,
                                        "isRowLevel": false,
                                        "actionType": "UIAction",
                                        "label": "Send SMS",
                                        "icon": "fa fa-wechat",
                                        "btnCss": "btn btn-success btn-xs",
                                        "componentType": "sendSms",
                                        "componentId": "e1iOtUiNDu",
                                        "functionName": "sendSms",
                                        "modalWidth": "200px",
                                        "modalHeight": "200px",
                                        "class": "",
                                        "confirmMessage": "Are you sure you want to change"
                                    }
</td>
<td>
componentType - sendSms/form/report/edit
</td>
</tr>
<tr>
<th>
CustomFunctions  - to perform Custom Functionality on data
</th>
<td>
  {
                                        "isBulk": false,
                                        "isRowLevel": true,
                                        "label": "",
                                        "icon": "fa fa-trash",
                                        "btnCss": "btn btn-danger btn-xs",
                                        "actionType": "CustomFunctions",
                                        "functionName": "fn_deleteredeem",
                                        "class": "",
                                        "confirmMessage": "Are you sure you want to delete this record."
                                    }
</td>
<td>
"actionType": "CustomFunctions",<br>
                                        "functionName"- function name to perform action on data
</td>
</tr>
<tr>
<th>
UpdateColumnValue - to perform switch value  
</th>
<td>
{
                                        "isBulk": false,
                                        "isRowLevel": true,
                                        "actionType": "UpdateColumnValue",
                                        "fieldName": "Isanswered",
                                        "class": "elearning_AskQueries",
                                        "values": [
                                            {
                                                "value": true,
                                                "label": "Yes",
                                                "btnCss": "btn btn-info btn-xs",
                                                "icon": "",
                                                "confirmMessage": "Is Answered!"
                                            },
                                            {
                                                "value": false,
                                                "label": "No",
                                                "btnCss": "btn btn-info btn-xs",
                                                "icon": "",
                                                "confirmMessage": "Is Answered!"
                                            }
                                        ]
                                    }
</td>
<td></td>
</tr>
</table>

















