Report JSON Format
```yaml
{
  "rpTitle": "videos",                                              * Report title is Videos.
  "rpDescription": "",                                              * report description nothing.
  "rpType": "List",                                                 * report type is list.
  "bgColor": "#fff",                                                * background color os white.
  "allowExcelExport": true,                                         * used to allow or not allow excel export functionality.value should be true/false.                                                               
  "isFilterCollapsible": true,                                      * used to show or hide filter row. the value should be true/false.
  "showSerialNos": true,                                            * used to show or hide serial numbers on row level. the value should be true/false.
  "allowSelectAll": false,                                          * used to show or hide checkbox on row level. The value should be true/false.
  "VerticalViewOnMobile": false,                                    * used to display or not display vertical view on Mobile. the value should be true or 
                                                                        false.
"hideActionsAfter":4,                                               * hide actions button or show action in three dot button click
  "rows": [                                                         * one row is divided into 12 column .this is bootstrap grid sysytem ,row is a array 
                                                                        type value.
      "type": "HeaderPanel",                                        * row type contain the first HeaderPanel means all the information related header.
      "columns": [                                                  * this is the first column in row. this is an array type value.
        {
          "colxs": "8",                                             * It occupies 66% width and displays on a mobile device. 
          "colmd": "11",                                            * It occupies 11 column width out off 12 and displays on a desktop device. 
          "collg": "11",                                            * It occupies 11 column width out off 12  and displays on a desktop device. 
          "colsm": "8",                                             * It occupies 66% width and displays on a tablate,laptop device. 
          "widget": {                                               * widget is a object type value inside column array.
            "type": "HeaderTag",                                    * HeaderTag type contain header related information.
            "bgcolor": "#fff",                                      * background color is white.
            "label": "Edit/Delete videos",                          * label name is Edit/Delete videos.     
            "description": "",                                      * description is nothing.
            "data": null                                            * data is null.
          }
        },
        {
          "colxs": "4",                                             * It occupies 33% width and displays on a mobile device.
          "colmd": "1",                                             * It occupies 1 column width out off 12  and displays on a laptop device.
          "collg": "1",                                             * It occupies 1 column width out off 12  and displays on a desktop device.
          "colsm": "4",                                             * It occupies 33% width and displays on a tablet device.
          "widget": {                                               * widget is a object type feild.
            "type": "CreateButton",                                 * To Add new record display button based on their widget properties such as label, 
                                                                      icon, className, etc...
            "bgcolor": "#fff",                                      * background color is white.
            "icon": "fa fa-plus",                                   * icon is fa-plus.
            "className": "btn btn-info btn-xs",                     * classname is button info extra small.
            "label": "Add",                                         * label name is add.
            "description": "",                                      * description is nothing.
            "data": [                                               * data is inner array of widget.
              {
                "formid": "3aHPTyGq6T"                              * objectId of form to edit data.formid is 3aHPTyGq6T.
              }
            ]
          }
        }
      ]
    },
    {
      "type": "FilterPanel",                                        * row type contain second FilterPanel means all the information filter data.
      "columns": [                                                  * this is the second column in row. this is an array type value.
        {
          "colxs": "",                                              * This is the extra small column system means display on a mobile device.
          "colmd": "",                                              * This is the medium column system means display on a laptop device.
          "collg": "",                                              * This is the large column system means display on a desktop device.
          "widget": {                                               * this is the object type widget field.
            "type": "CriteriaField",                                * default search query for Filter.widget type is CriteriaField.
            "filter": [                                             * this is the filter array inside the widget object.
              {
                "whereCondition": {                                 * WHERE clause is used to extract only those records that fulfill a specified
                                                                          condition. 
                  "CreatedBy": {                                    * CreatedBy is the pointer name inside _User class.
                    "__type": "Pointer",                            * type is pointer.
                    "className": "_User",                           * classname is User.
                    "objectId": "#ucerId#"                          * objectId is ucerId means start with # and end with # type object.
                  },
                  "#$or": [                                         * either execute wherecondition otherwise execute or condition.
                    {
                      "Type": {                                     * this is inner object of or condition.                                            
                        "#$exists": false                           * type exists then it always returns false.
                      }
                    },
                    {
                      "Type": "Video"                              * type is video.
                    }
                  ]
                },
                "aggregateKey": []                                * aggregateKey is used to create group total query.this is array type combination of 
                                                                     column key.
              }
            ]
          }
        },
        {
          "colxs": "12",                                         * It occupies 100% width and displays on a mobile device.
          "colmd": "3",                                          * It occupies 3 column width out off 12 and displays on a laptop device.
          "collg": "3",                                          * It occupies 3 column width out off 12 and displays on a desktop device.
          "widget": {                                            * this is the object type widget field.
            "type": "TextBox",                                   * widget type is TextBox.
            "id": "TextBox3964",                                 * id for unique identification.
            "dataType": "String",                                * datatype is string.
            "bgColor": "#ffffff",                                * background color is white.
            "inputType": "MobileNumber/AutoCapitalise",          * used for mobile number search validation. if you use MobileNumber than defaultcountry 
                                                                    is mandatory./used for input value display in Uppercase Letter.
            "defaultcountry": "in",                              * defaultcountry type is india.
            "minLength": 1,                                      * minLength is 1.
            "maxLength": 10,                                     * maxLength is 10.
            "label": "Name",                                     * label ia name.
            "description": "",                                   * description is nothing.
            "displayKey": "",                                    * displayKey is nothing.
            "valueKey": "VideoName",                             * valueKey is VideoName.
            "filter": [                                          * which is use to filter data .this is array type field.
              {
                "whereCondition": {                              * WHERE clause is used to extract only those records that fulfill a specified condition.
                  "VideoName": {                                 * this is video name.
                    "#$regex": "#userid#",                       * if regular expretion is start with # and end with # inside userid .
                    "#$options": "i"                             * then option return i.
                  }
                },
                "aggregateKey": ""                               * aggregate key is used to create group total query.
              }
            ],
            "placeholder": ""
          }
        },
        {
          "colxs": "12",                                        * It occupies 100% width and displays on a mobile device.
          "colmd": "3",                                         * It occupies 3 column width out off 12 and displays on a laptop device.
          "collg": "3",                                         * It occupies 3 column width out off 12 and displays on a desktop device.
          "widget": {                                           * this is the object type widget feild.
            "type": "DropDown",                                 * type is dropdown.
            "id": "DropDown3397",                               * id is DropDown3397.
            "dataType": "String",                               * dataType is string.
            "bgColor": "bg-b-green",                            * bgColor is green.
            "label": "Course",                                  * label is Course. 
            "description": "",                                  * description is nothing.
            "displayKey": "CourseTitle",                        * displayKey is CourseTitle.
            "valueKey": "objectId",                             * valueKey is objectId.
            "parent":"DropDown3",                               * dropdown list depends on parent dropdown (imp:data binding Query is required based on parent value)
            "data": [                                           * data is array type feild inside widget.
              {
                "class": "elearning_Course",                    * here we use class as a elearning_Course.
                "whereCondition": {                             * where condition is object type feild inside data array.
                  "CreatedBy": {                                * this is the pointer name.it is an object type field inside where condition object.
                    "__type": "Pointer",                        * type is pointer.
                    "className": "_User",                       * class name is User.
                    "objectId": "#ucerId#"                      * objectId is start with # and end with #.
                  }
                },
                "keys": [                                       * keys is array type value inside the data array.
                  "CourseTitle"                                 * keys name is CourseTitle. 
                ]
              }
            ],
            "filter": [                                         * this is the second array type value use for filter data.
              {
                "class": "elearning_Videos",                    * class is elearning_Videos.
                "whereCondition": {                             * where condition is object type feild inside filter array.
                  "CoursePtr": {                                * this is the pointer name.it is an object type field inside where condition object.
                    "__type": "Pointer",                        * CoursePtr is pointer type field. 
                    "className": "elearning_Course",            * class name is elearning_Course.
                    "objectId": "#searchptr#"                   * objectId is start with # and end with # and inside searchptr as a pointer field.
                  }
                },
                "aggregateKey": ""                              * aggregate key is used to create group total query.
              }
            ],
            "placeholder": "" 
          }
        },
        {
          "colxs": "12",                                      * It occupies 100% width and displays on a mobile device.
          "colmd": "3",                                       * It occupies 3 column width out off 12 and displays on a laptop device.
          "collg": "3",                                       * It occupies 3 column width out off 12 and displays on a desktop device.
          "widget": {                                         * this is the object type field.
            "type": "StaticDropdown",                         * used to create static dropdown list. widget type is StaticDropdown.
            "id": "DropDown3395",                             * id is DropDown3395.
            "dataType": "String",                             * dataType is string.
            "bgColor": "bg-b-green",                          * bgColor is green.
            "label": "Type",                                  * label is type.
            "description": "",                                * description is nothing.
            "displayKey": "name",                             * displayKey is name.
            "valueKey": "value",                              * valueKey is value.
            "data": [                                         * data is the array field inside widget the object.
              {
                "name": "Free",                               * name is free.
                "value": "Free"                               * value is free.
              },
              {
                "name": "Paid",                               * name is paid.
                "value": "Paid"                               * value is paid.
              }
            ],
            "filter": [                                        * filter is the array type field inside the widget object.
              {
                "whereCondition": {                            * whereCondition is the object type field inside filter array.
                  "VideoPaidType": "#VideoPaidType#"           * start with # and end with # VideoPaidType
                },
                "aggregateKey": ""                             * aggregate key is used to create group total query.
              }
            ],
            "placeholder": ""
          }
        },
{
                            "colxs": "12",                     * It occupies 100% width and displays on a mobile device.
                            "colmd": "3",                      * It occupies 3 column width out off 12 and displays on a laptop device.
                            "collg": "3",                      * It occupies 3 column width out off 12 and displays on a desktop device.
                            "widget": {                        * this is object type widget field.
                                "type": "FromDate",            * widget type is fromdate.
                                "id": "formdate1",             * id is formdate1.
                                "bgColor": "",                 * bgcolor is nothing.
                                "label": "From Date",          * label is nothing 
                                "description": "",             * description is nothing.
                                "defaultValue": "#today#/#yesterday#/#fotm#/#folm#/#foty#/#foly#/#fotfy#/#folfy#/#fotq#/#folq#/#7daysbefore#",
                                "valueKey": "Sale_Date",       * valueKey is Sale_Date.
                                "filter": [                    * filter is array type field inside widget object.
                                    {
                                        "query": "Sale_Date"    * query is the sale date.
                                    }
                                ]
                            }
                        },
                        {
                            "colxs": "12",                      * It occupies 100% width and displays on a mobile device.
                            "colmd": "3",                       * It occupies 3 column width out off 12 and displays on a laptop device.
                            "collg": "3",                       * It occupies 3 column width out off 12 and displays on a desktop device.
                            "widget": {                         * this is the object type field.
                                "type": "ToDate",               * widget type is todate.
                                "id": "todate1",                * id is todate1.
                                "bgColor": "",                  * bgcolor is nothing.
                                "label": "To Date",             * lagel is to date.
                                "description": "",              * description is nothing.
                                "defaultValue": "#today#/#yesterday#/#fotm#/#folm#/#foty#/#foly#/#fotfy#/#folfy#/#fotq#/#folq#/#7daysbefore#",
                                "valueKey": "Sale_Date",        * valueKey is sale date.
                                "filter": [                     * filter is the array type field inside the widget object.
                                    {
                                        "query": "Sale_Date",    * query is sale date.
                                        "aggregateKey": ""       * aggregate key is used to create group total query.
                                    }
                                ]
                            }
                        },
        {
          "colxs": "12",                                          * It occupies 100% width and displays on a mobile device.
          "colmd": "2",                                           * It occupies 2 column width out off 12 and displays on a laptop device.
          "collg": "2",                                           * It occupies 2 column width out off 12 and displays on a desktop device.
          "widget": {                                             * widget is a object type field.
            "type": "Button",                                     * widget type is button.
            "icon": "fa fa-plus",                                 * icon is fa-plus.
            "className": "btn btn-info",                          * class name is btn-info.
            "label": "Search",                                    * label is Search.
            "description": "",                                    * description is nothing.
            "filter": [                                           * filter is a array type fieldinside widget object.
              {
                "class": "elearning_Videos",                      * class used here elearning_Videos.
                "whereCondition": {                               * whereCondition is the object typ rfield inside filter array.
                  "CreatedBy": {                                  * CreatedBy is a pointer value inside User class.
                    "__type": "Pointer",                          * type is pointer.
                    "className": "_User",                         * class name is User.
                    "objectId": "#ucerId#"                        * object id is start with # and end with #.
                  }
                },
                "keys": [                                         * keys is array type value inside the widget object.
                  "CoursePtr.CourseTitle",                        * access CourseTitle value by using pointer data type.
                  "SubjectsPtr.SubjectName",                      * access SubjectName value by using Su.bjectsPtr
                  "VideoName",                                    * keys array contain VideoName.
                  "VideoPaidType",                                * keys array contain VideoPaidType.
                  "VideoLogo",                                    * keys array contain VideoLogo.
                  "VideoUrl",                                     * keys array contain VideoUrl.
                  ""                                              * return blank value.
                ]
              }
            ]
          }
        }
      ]
    },
    {
      "type": "BodyPanel",                                         * To display body of report.
      "columns": [                                                 * this is the third column in the row. this is an array type value.                                  
        {
          "colxs": "12",                                           * It occupies 100% width and displays on a mobile device.
          "colmd": "12",                                           * It occupies 100% width and displays on a laptop device.
          "collg": "12",                                           * It occupies 100% width and displays on a desktop device.
          "widget": {                                              * this is the object type field inside columns array.
            "type": "table",                                       * widget type is table.
            "columns": [                                           * this is inner array type field inside widget.
              {
                "displayName": "User Name",                        * to display heading of column name.displayName is User Name.
                "columnName": "#Title #Name",                      * to access field data from object.columnName is  Title #Name.                   
                "alignment": "center",                             * to align text in cell use left/right/center.alignment is center.
                "format": "",                                      * to display column data in special format e.g. image,ddmmyy,etc.format is blank.
                "round": "",                                       * round is blank.
                "fontsize": 12,                                    * fontsize is 12.                                
                "bold": null,                                      * bold is null.
                "italic": null,                                    * italic is null.
                "bgcolor": "",                                     * bgcolor is blank.
                "fontcolor": ""                                    * fontcolor is blank.            
              },
              {
                "displayName": "Startdatetime",                    * to display heading of column name.displayName is Startdatetime.
                "columnName": "Startdatetime",                     * to access field data from object.columnName is Startdatetime.
                "alignment": "left",                               * to align text in cell use left/right/center.alignment is left.
                "format": "mmddyy",                                * to display column data in special format e.g. image,ddmmyy,etc.date format is 
                                                                      mmddyy.
                "round": "",                                       * round is blank.
                "bgcolor": "",                                     * bgcolor is blank.
                "fontcolor": ""                                    * fontcolor is blank.
              },
              {
                "displayName": "Price",                            * to display heading of column name.displayName is price.
                "columnName": "Price",                             * to access field data from object.columnName is price.
                "alignment": "right",                              * to align text in cell use left/right/center.alignment is right.
                "format": "INR",                                   * to display column data in special format e.g. image,ddmmyy,etc.format in rupees.
                "round": "",                                       * round nothing.
                "bgcolor": "",                                     * bgcolor nothing.
                "fontcolor": ""                                    * fontcolor nothing.
              },
              {
                "displayName": "EmailOptOut",                      * to display heading of column name.displayName is EmailOptOut.
                "columnName": "EmailOptOut",                       * .to access field data from objectcolumnName is EmailOptOut.
                "alignment": "center",                             * to align text in cell use left/right/center.alignment is center.
                "format": "boolean",                               * to display column data in special format e.g. image,ddmmyy,etc.format is boolean.                      
                "round": "",                                       * round nothing.
                "displayValue": {                                  * {"true":"Paid","false":"Free"} displayValue is the inner object type field.
                  "true": "Active",                                * true is active.
                  "false": "In-active"                             * false is inactive.
                },
                "fontsize": 12,                                    * fontsize is 12.
                "bold": null,                                      * bold is null.
                "italic": null,                                    * italic is null.
                "bgcolor": "",                                     * bgcolor is nothing.
                "fontcolor": ""                                    * is nothing.
              },
              {
                "displayName": "Course",                           * to display heading of column name.displayName is Course.
                "columnName": "CoursePtr.CourseTitle",             * access columnName by using CoursePtr.CourseTitle
                 "alignment": "center",                            * to align text in cell use left/right/center.alignment is center.
                "format": "",                                      * to display column data in special format e.g. image,ddmmyy,etc.format is nothing.
                "round": "",                                       * round is nothing.
                "fontsize": 12,                                    * fontsize is 12.
                "bold": null,                                      * bold is null.
                "italic": null,                                    * italic is null.
                "bgcolor": "",                                     * bgcolor is nothing.
                "fontcolor": ""                                    * fontcolor is blank.
              },
              {
                "displayName": "Logo",                             * to display heading of column name.displayName is logo.
                "columnName": "VideoLogo",                         * to access field data from object.columnName is VideoLogo.
                "alignment": "center",                             * to align text in cell use left/right/center.alignment is center.
                "format": "image",                                 * to display column data in special format e.g. image,ddmmyy,etc.format is image.
                "round": "",                                       * round blank.
                "bgcolor": "",                                     * bgcolor blank.
                "fontcolor": "",                                   * fontcolor blank.
                 "bold": null,                                     * bold is null.
                "italic": null                                     * italic is null.
              },
              {
                "displayName": "ColOther",                         * to display heading of column name.displayName is ColOther.
                "columnName": "ColOther",                          * to access field data from object.columnName is ColOther.
                "alignment": "center",                             * to align text in cell use left/right/center.alignment is center.
                "format": "onedecimal/twodecimal/percent/USD/12hrtime/mmddyy/string",
                "round": "",                                       * round is blank.
                "bgcolor": "",                                     * bgcolor is blank.
                "fontcolor": "",                                   * fontcolor is blank.
                 "bold": null,                                     * bold is null.
                "italic": null                                     * italic is null.
              }
              
            ],
            "actions": [                                           * this is a array type value inside the widget.
              {
                "label": "",                                       * label is blank.
                "icon": "fa fa-pencil",                            * icon is fa-pencil. 
                "btnCss": "btn btn-success btn-xs",                * btnCss is  button success extra small.
                "actionType": "Edit",                              * actionType is edit.             
                "data": [                                          * this is the array type value inside actions array widget.
                  {
                    "formId": "3aHPTyGq6T",                        * objectId of form to edit data.formId is 3aHPTyGq6T.
                    "class": "elearning_Videos"                    * class use elearning_Videos.
                  }
                ]
              },
              {
                "isBulk": false,                                   * to perform bulk level ui action
                "isRowLevel": true,                                * to perform row level ui action
                "label": "",                                       * label nothing.
                "icon": "fa fa-trash",                             * delete icon.
                "btnCss": "btn btn-danger btn-xs",                 * denger extra small button.
                "actionType": "Delete",                            * actionType is delete.
                "data": [                                          * this is the array type value inside actions array widget.     
                  {
                    "class": "elearning_Videos"                    * class is elearning_Videos.
                  }
                ]
              },
              {
                "isBulk": false,                                   * to perform bulk level UI action
                "isRowLevel": true,                                * to perform row-level UI action
                "actionType": "UIAction",                          * actionType is UIAction.
                "label": "Build apk",                              * label is Build apk.
                "componentType": "edit",                           * sendSms/form/report/edit.componentType is edit.
                "componentId": "T9l3lSGkaH",                       * componentId is T9l3lSGkaH.
                "functionName": "BuildAppConfig",                  * function name to perform action on data.functionName is BuildAppConfig.
                "icon": "fa fa-money",                             * icon is fa-money.
                "btnCss": "btn btn-primary btn-xs",                * button use as a primary extra small.
                "modalWidth": "100",                               * modalWidth is 100.
                "modalHeight": "100",                              * modalHeight is 100.
                "class": "elearning_BuildConfig",                  * class use elearning_BuildConfig.
                "confirmMessage": "Are you sure to trigger apk?"   * confirm message is Are you sure to trigger apk?
              },
              {
                "isBulk": false,                                    * to perform bulk level UI action
                "isRowLevel": true,                                 * to perform row-level UI action
                "actionType": "UpdateColumnValue",                  * to perform switch value.actionType is UpdateColumnValue.
                "fieldName": "EmailOptOut",                         * fieldName is EmailOptOut.
                "class": "crm_Contact",                             * class is crm_Contact.
                "values": [                                         * this is an array type field inside action array.
                  {
                    "value": "true",                                * value is true.
                    "label": "Yes",                                 * label is yes.
                    "btnCss": null,                                 * btn null.
                    "icon": null,                                   * icon is null.
                    "confirmMessage": null                          * confirmMessage is null.
                  },
                  {
                    "value": "false",                               * value is false.
                    "label": "No",                                  * label is know.
                    "btnCss": "btn btn-info btn-xs",                * button info extra small.
                    "icon": "fa fa-square-o",                       * icon is square-o.
                    "confirmMessage": ""                            * confirmMessage is blank.
                  }
                ]
              },
              {
                "label": null,                                      * label is null.
                "icon": "fa fa-eye",                                * icon is label.
                "btnCss": "btn btn-info btn-xs",                    * button info extra small.
                "actionType": "Detail",                             * actionType is details.
                "data": [                                           * data is an inner array of actions array.
                  {
                    "viewId": "aDtUH4wITH",                         * viewId is aDtUH4wITH.
                    "class": "crm_Contact"                          * class is crm_Contact.
                  }
                ]
              },
              {
                "label": null,                                      * label is null.
                "icon": "fa fa-eye",                                * icon is fa-eye.
                "btnCss": "btn btn-info btn-xs",                    * button info extra small.
                "actionType": "View",                               * actionType is view.
                "data": [                                           * data is an inner array of widgets.
                  {
                    "formId": "K1bdJtyUc7",                         * objectId of form to edit data.formId is K1bdJtyUc7.
                    "class": "elearning_BuildConfig"                * class is elearning_BuildConfig.
                  }
                ]
              },
              {
                "isBulk": false,                                    * to perform bulk level UI action
                "isRowLevel": true,                                 * to perform row level ui action
                "label": "",                                        * label is blank.
                "icon": "fa fa-trash",                              * icon is fa-trash.
                "btnCss": "btn btn-danger btn-xs",                  * button denger extra small.
                "actionType": "CustomFunctions",                    * to perform Custom Functionality on data.actionType is CustomFunctions.
                "functionName": "fn_deleteredeem",                  * function name to perform action on data.functionName is fn_deleteredeem. 
                "class": "",                                        * class is nothing.
                "confirmMessage": "Are you sure you want to delete this record."
              }
            ],
            "aggregaterow": [                                       * this is the array inside the widget.
              {
                "aggregaterowlabel": "Fee Balance",                 * aggregaterowlabel is Fee Balance.
                "alignment": "left",                                * to align text in cell use left/right/center.alignment is left.
                "fontsize": "18",                                   * fontsize is 18.
                "bold": true,
                "italic": false,
                "bgcolor": "",                                      * bgcolor is nothing.
                "fontcolor": "",                                    * fontcolor is nothing.
                "values": [                                         * values is the inner array inside aggregaterow array.
                  {
                    "columnno": 11,                                 * columnno is 11.        
                    "aggregationType": "total",                     * aggregationType is total.
                    "aggregateKey": "BalanceFees",                  * aggregateKey is used to create group total query.aggregateKey is BalanceFees. 
                    "defaultAggregateQuery": "{\"condition\":\"match={'CreatedBy':'#currentUserId#'}&group={'objectId':'BranchId','total':{'$sum':'$BalanceFees'}}\",\"className\":\"careerhub_TblStudent\"}"
                  }
                ]
              }
            ],
            "settings": [],                                        * this is the array type field.
            "pagination": {                                        * this is object type field.
              "currentPage": 1,                                    * currentPage is 1.
              "recordsPerPage": 10,                                * recordsPerPage is 10.
              "upperPageBound": 5,                                 * upperPageBound is 5.
              "lowerPageBound": 0,                                 * lowerPageBound is 0.
              "isPrevBtnActive": false,
              "isNextBtnActive": false,
              "pageBound": 5                                       * pageBound is 5.
            },
            "bgColor": "#FF5370",                                  * background color property.
            "label": "",                                           * label is nothing.
            "description": "",                                     * description is nothing.
            "data": [                                              * this is array type field inside widget.
              {
                "class": "elearning_Videos",                       * class is elearning_Videos.
                "whereCondition": {                                * whereCondition is object type field inside data array.
                  "CreatedBy": {                                   * CreatedBy is object type value inside where condition.
                    "__type": "Pointer",                           * type is pointer.
                    "className": "_User",                          * class name is User.
                    "objectId": "#ucerId#"                         * objectId start with # and end with #.
                  },
                  "#$or": [                                        *  either execute wherecondition otherwise execute or condition.
                    {
                      "Type": {                                    * this is inner object of or condition.
                        "#$exists": false                          * type exists then it always returns false.
                      }
                    },
                    {
                      "Type": "Video"                              * type is video.
                    }
                  ]
                },
                "keys": [                                          * this is an array type field.
                  "CoursePtr.CourseTitle",                         * access CourseTitle value by using pointer data type.
                  "SubjectsPtr.SubjectName",                       * access SubjectName value by using Su.bjectsPtr
                  "VideoName",                                     * keys array contain VideoName.
                  "VideoPaidType",                                 * keys array contain VideoPaidType.
                  "VideoLogo",                                     * keys array contain VideoLogo.
                  "video URL"                                      * keys array contains a video URL.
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
<b>row:</b> array of type and columns object. <br/>
type : 1. HeaderPanel  2. FilterPanel  3. BodyPanel
<br/>
1. <b>HeaderPanel:</b> It is used to display title of report and add button to add record. <br>
  In HeaderPanel sub widget - HeaderTag and CreateButton <br/>
a. HeaderTag : Heading of the report <br/>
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
value key - it is mandatory. it used to create search condition query.<br>
filter - it is mandatory. It used to create a search textbox criteria query. In where condition object start with and end with # replace with extended class property value.<br>

aggregateKey - it is optional.it is used for group total depends on textbox search criteria.<br>
<hr>
2.<b> DropDown</b>: used to to create drop down list.<br>
id - it is mandatory and unique. <br>
dataType - String/Number/Boolean <br>
displayKey - to display name on dropdown <br>
valueKey - to search value for dropdown. <br>
data - to bind data to dropdown depends on data whereCondition object and class. It binds value to the drop down list depends on displaykey and valuekey property. And keys array to bind with whereCondition to find particular column. <br>

filter - to create a search query depends on the selected value. Selected value replace with start and end with # value and create a search query.<br>
<hr>
3. <b>StaticDropdown </b>: used to create static dropdown list. <br>
id - it is mandatory and unique. <br>
datatype - String/Number/Boolean <br>
data - to bind and display list options use name and value property. name property bind with displaykey value and value property bind with valuekey property. <br>
filter - to create search query depends on selected value and selected value replace with start and end with # when datatype is String & number and if datatype is Boolean it  replace with 0. <br>
4.<b>FormDate</b> : to create between date query it create from date query depends on valueKey.<br><hr>
5. <b> ToDate </b>: to create between date query it create to date query depands on valuekey. filter is used to merge from date and to date value and it create search query.  <br/><hr>
6. <b>Button </b>:  To create main query <hr>
<br>
<b>type</b>:BodyPanel widget contains two types. <br> a. table <br/> b.kanban <br>

<b> columns </b>: array of display column format. this array contain following properties:<br>
b. columnName - to access field data from object e.g. "Email". To merge no. of column in single column use # prefix with column name e.g. "#FirstName #LastName". To get pointer value use period symbol in column name e.g. "UserId.Name".<br>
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
                                                "confirm message": "Is Answered!"
                                            }
                                        ]
                                    }
</td>
<td></td>
</tr>
</table>

