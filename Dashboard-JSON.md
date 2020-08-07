Dashboard Configuration file.

<pre>
<code>
{
    "dbTitle": "Dashboard(Dummy Dashboard)",
    "dbDescription": "",
    "bgColor": "",
    "rows": [
        {
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "8",
                    "collg": "8",
                    "widget": {
                        "type": "customeTag",
                        "bgColor": "#FFF",
                        "label": "Dashboard",
                        "description": "",
                        "data": null
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "4",
                    "collg": "4",
                    "widget": {
                        "type": "customeHtml",
                        "bgColor": "#FFF",
                        "label": "",
                        "description": "",
                        "data": [
                            {
                                "type": "",
                                "options": [
                                    "Today",
                                    "Yesterday",
                                    "This week",
                                    "Last 7 days",
                                    "Last week",
                                    "Last 14 days",
                                    "This month",
                                    "Last month",
                                    "Last 30 days"
                                ],
                                "default": "This week"
                            }
                        ]
                    }
                }
            ]
        },
        {
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "4",
                    "collg": "4",
                    "widget": {
                        "type": "Card",
                        "icon": "fa fa-user-o",
                        "bgColor": "#277745",
                        "label": "Total Contacts",
                        "description": null,
                        "data": {
                            "id": "dbcfffca-ff02-8fce-6085-a00bac831bfc",
                            "queryType": "",
                            "class": "crm_Contact",
                            "query": "count=1",
                            "key": "count"
                        },
                        "filter": {
                            "queryType": "function",
                            "class": "functions/UniqueQuery",
                            "query": "{\n    \"condition\": \"match={'updatedAt':{#filterCondition#}}&group={'objectId':null,'Total':{'$sum':1}}&project={'objectId':1,'Total':1}\",\n    \"className\": \"crm_Contact\"\n}",
                            "key": "Total"
                        }
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "4",
                    "collg": "4",
                    "widget": {
                        "type": "Card",
                        "icon": "fa fa-money",
                        "bgColor": "#ffd107",
                        "label": "Total Deals",
                        "description": null,
                        "data": {
                            "id": "xyValue",
                            "queryType": "",
                            "class": "crm_Deal",
                            "query": "count=1",
                            "key": "count"
                        }
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "4",
                    "collg": "4",
                    "widget": {
                        "type": "Card",
                        "icon": "fa fa-book",
                        "bgColor": "#17a2b8",
                        "label": "Total Calls",
                        "description": null,
                        "data": {
                            "id": "312dde34-cda8-58a8-34ee-25dcc10a9ffb",
                            "class": "crm_Call",
                            "query": "count=1",
                            "key": "count"
                        },
                        "filter": {
                            "queryType": "function",
                            "class": "functions/UniqueQuery",
                            "query": "{\n    \"condition\": \"match={'updatedAt':{#filterCondition#}}&group={'objectId':null,'Total':{'$sum':1}}&project={'objectId':1,'Total':1}\",\n    \"className\": \"crm_Call\"\n}",
                            "key": "Total"
                        }
                    }
                }
            ]
        },
        {
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "6",
                    "collg": "6",
                    "col": "12",
                    "widget": {
                        "type": "chart",
                        "charttype": "Line",
                        "label": "Sales",
                        "y-axis-label": "Average Sales",
                        "x-axis-label": "Date",
                        "fill": false,
                        "lineTension": 0.1,
                        "backgroundColor": "rgba(75,192,192,0.4)",
                        "borderColor": "rgba(75,192,192,1)",
                        "borderCapStyle": "butt",
                        "borderDash": [],
                        "borderDashOffset": 0,
                        "borderJoinStyle": "miter",
                        "pointBorderColor": "rgba(75,192,192,1)",
                        "pointBackgroundColor": "#fff",
                        "pointBorderWidth": 1,
                        "pointHoverRadius": 5,
                        "pointHoverBackgroundColor": "rgba(75,192,192,1)",
                        "pointHoverBorderColor": "rgba(220,220,220,1)",
                        "pointHoverBorderWidth": 2,
                        "pointRadius": 1,
                        "pointHitRadius": 10,
                        "description": "",
                        "data": [
                            {
                                "id": "xyValue",
                                "class": "functions/UniqueQuery",
                                "displayField": [
                                    {
                                        "x": "objectId",
                                        "y": "Total"
                                    }
                                ],
                                "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#','TxnStatus':'Success'}&group={'objectId':{'$dayOfMonth':'$StartDate'},'Total':{'$sum':'$Price'}}&project={'objectId':1,'Total':1,'StartDate':1}\",\n    \"className\": \"elearning_Subscriptions\"\n}"
                            }
                        ]
                    }
                },
                {
                    "colxs": "12",
                    "colsm": "6",
                    "colmd": "6",
                    "collg": "6",
                    "widget": {
                        "type": "chart",
                        "charttype": "Bar",
                        "label": "Users",
                        "y-axis-label": "No.of Users",
                        "x-axis-label": "User Types",
                        "backgroundColor": "#FF6384",
                        "borderColor": "rgba(255,99,132,1)",
                        "borderWidth": 1,
                        "hoverBackgroundColor": "rgba(255,99,132,1)",
                        "hoverBorderColor": "rgba(255,99,132,1)",
                        "description": "",
                        "data": [
                            {
                                "id": "xyValue",
                                "class": "functions/UniqueQuery",
                                "displayField": [
                                    {
                                        "x": "name",
                                        "y": "Total"
                                    }
                                ],
                                "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#'}&group={'objectId':'$IsPaid','Total':{'$sum':1},'IsPaid':{'$first':'$IsPaid'}}&project={'name':{'$cond':[{'$eq': ['$IsPaid',true]},'Paid','Free']},'Total':1,'IsHepaid':1}\",\n    \"className\": \"elearning_Customer\"\n}"
                            }
                        ],
                        "filter": {
                            "id": "xyValue",
                            "class": "functions/UniqueQuery",
                            "displayField": [
                                {
                                    "x": "name",
                                    "y": "Total"
                                }
                            ],
                            "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#','updatedAt':{#filterCondition#}}&group={'objectId':'$IsPaid','Total':{'$sum':1},'IsPaid':{'$first':'$IsPaid'}}&project={'name':{'$cond':[{'$eq': ['$IsPaid',true]},'Paid','Free']},'Total':1,'IsHepaid':1}\",\n    \"className\": \"elearning_Customer\"\n}"
                        }
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "4",
                    "collg": "4",
                    "widget": {
                      "type": "chart",
                      "charttype": "Pie",
                      "label": "Student Pie Graph",
                      "backgroundColor": [
                        "#FF6384",
                        "#36A2EB",
                        "#FFCE56",
                        "#FFDE26",
                        "#FFCE34",
                        "#FFEE67"
                      ],
                      "hoverBackgroundColor": [
                        "#FF6384",
                        "#36A2EB",
                        "#FFCE56",
                        "#FFDE26",
                        "#FFCE34",
                        "#FFEE67"
                      ],
                      "description": "",
                      "data": [
                        {
                          "id": "xvalue",
                          "class": "w_Student",
                          "displayField": [
                            "Name"
                          ],
                          "query": "keys=Name"
                        },
                        {
                          "id": "yvalue",
                          "class": "w_Student",
                          "displayField": [
                            "Marks"
                          ],
                          "query": "keys=Marks"
                        }
                      ]
                    }
                  }            
            ]
        },
        {
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "6",
                    "collg": "6",
                    "widget": {
                        "type": "table",
                        "tabletype": "basic",
                        "columnlabels": [
                            {
                                "displayValue": "Task Name",
                                "columnValue": "TaskName"
                            },
                            {
                                "displayValue": "Related To",
                                "columnValue": "RelatedTo.Name"
                            },
                            {
                                "displayValue": "Due Date",
                                "columnValue": "DueDate.iso",
                                "format": "ddmmyy"
                            },
                            {
                                "displayValue": "Is Completed",
                                "columnValue": "IsCompleted"
                            },
                            {
                                "displayValue": "Owner",
                                "columnValue": "Owner.FirstName"
                            }
                        ],
                        "bgColor": "#FF5370",
                        "label": "My Tasks",
                        "description": "",
                        "data": [
                            {
                                "id": "primaryvalue",
                                "class": "crm_Task",
                                "query": "where={\"Owner\":{\"$inQuery\":{\"where\":{\"UserId\":{\"$inQuery\":{\"where\":{\"objectId\":\"#ucerId#\"},\"className\":\"_User\"}}},\"className\":\"crm_Users\"}}}&order= -updatedAt&limit=10&keys=TaskName,RelatedTo.Name,IsCompleted,DueDate,Owner.FirstName"
                            }
                        ]
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "6",
                    "collg": "6",
                    "widget": {
                        "type": "report",
                        "reportId": "XoQPZwYbjT",
                        "filterKey": "createdAt"
                    }
                },
                {
                    "colxs": "12",
                    "colmd": "6",
                    "collg": "6",
                    "widget": {
                      "type": "List",                                    
                      "bgColor": "#FF5370",
                      "label": "Pune Location Student List",
                      "description": "",
                      "data": [
                        {
                          "id": "primaryvalue",
                          "class": "w_Student",
                          "displayField": [
                            "Name"
                          ],
                          "query": "where={\"Name\": {\"$select\": {\"query\": {\"className\": \"w_Student\",\"where\": {\"City\": \"Pune\"}},\"key\": \"Name\"}}}&keys=Name"
                        }
                      ]
                    }
                  }
                ]
              }
            ]
        }
    ]
  
}
</code>
</pre>
<br/>
<ul>
<h3> Notes:</h3>
<li><b> colxs, colmd, collg </b>-- used for responsible columns (bootstrap property) </li>
<li>
    <b>widget</b> --> type - customeTag,customeHtml,Card,chart,List,table,report <br/>
     1. <b>customeTag</b> - to display dashboard title<br/>
     2. <b>customeHtml</b> - to display filter dropdown list, it filters dashboard contents yearly, monthly, today, yesterday,etc...<br/>
     3. <b>Card</b> - to display total, count, etc. It use data and filter property for bind and filter query.<br/>
          a. <b>data</b> - <br/>
                <code>
                     "data": {
                            "id": "17b7a3c9-ddad-f419-6237-d5c65bc43d84",
                            "queryType": "",
                            "class": "elearning_Customer",
                            "query": "where={\"AppId\":{\"$inQuery\":{\"where\":{\"OwnerId\":{\"$inQuery\":{\"where\":
                                     {\"UserId\": {\"$inQuery\":\n{\"where\":{\"objectId\":\"#UserId#\"},\"className\":\"_User\"}}},     
                                     \"className\":\"elearning_Owner\"}}},\n\"className\":\"elearning_BuildConfig\"}},\"IsPaid\":true}
                                     &count=1",
                                    "key": "count"
                            }
                 </code>
               <br/>
              <b>queryType</b> - it should be function or nothing. if queryType ="function" class should be "function/UniqueQuery"
              <b>query</b> - query for get record. in query if you get start and end with # keyword that can be replace with extented class 
               values to get particular user record.
              <b>key<b/> - to bind property from get result to view
<br/>
            b. <b>filter</b> - to filter dashboard data <br/>
                        <code>
                        "filter": {
                                   "queryType": "function",
                                    "class": "functions/UniqueQuery",
                                    "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#','IsPaid':true,'updatedAt': 
                                     {#filterCondition#}}&group={'objectId':null,'Total':{'$sum':1}}&project={'objectId':1,'Total':1}\",\n    
                                     \"className\": \"elearning_Customer\"\n}",
                                    "key": "Total"
                                 }
                           </code>
                           query:- selected dropdown value replace with #filterCondition# and other start with and end with # value 
                            replace with that value from extended class.


</li>
<li>
<b>chart:</b><br/>
      <b>charttype </b> - Bar,Line,Pie </br>
      <b>y-axis-label</b> - to display y- axis label <br/>
      <b> x-axis-label </b> - to display x axis label <br/>
      <b>data</b> - to default display graphs query. here class property used for class name. displayField used for x and y axis value from getting result.</br>
     <b>filter:</b> to filter graph query. here #filterCondition# replace with filter option value

</li>
<li>
<b> table </b>: to display table format data <br/>
<b>columnlabels</b>: array of displayValue and columnValue. displayValue - used for display header of table and columnValue used for to get value from record. <br/>
<b> data </b>: same as above
</li>
<li>
<b> report:</b> to display report ui on dashboard <br/>
<b>reportId</b>: pass report objectId which you to display <br/>
<b>filterKey</b>: to create filter query based on column name of table <br/>
</li>
<li>
<b>List:</b> to display List view data. <br/>
</li>
</ul>










**JSON Documentation with code**

    "dbTitle": "Dashboard(Dummy Dashboard)",                           * Dashboard Title.
    "dbDescription": "",                                               * Dashboard Description.
    "bgColor": "",                                                     * css property as a background color.
    "rows": [                                                          * This is the array type value.one row inside 2 columns.
        {
            "columns": [                                               * This is first column. This is the array type of value. It contains two object 
                                                                          type records.
                {
                    "colxs": "12",                                     * -It occupies 100% width and displays on a mobile device.
                    "colmd": "8",                                      * -It occupies 66% width and displays on a laptop device.
                    "collg": "8",                                      * -It occupies 66% width and displays on a desktop device.
                    "widget": {                                        * This is object type widget inside columns array.
                        "type": "customeTag",                          * main purpose for heading.
                        "bgColor": "#FFF",                             * css  background color property. 
                        "label": "Dashboard",                          * display main property as a dashboard.
                        "description": "",                             * discriptions of widget .it is null.
                        "data": null                                   * data display null.
                    }
                },
                {
                    "colxs": "12",                                     * -It occupies 100% width and displays on a mobile device.
                    "colmd": "4",                                      * -It occupies 33% width and displays on a laptop device.
                    "collg": "4",                                      * -It occupies 33% width and displays on a desktop device.
                    "widget": {                                        * This is object type widget inside columns.
                        "type": "customeHtml",                         * main purpose for custome html changes.
                        "bgColor": "#FFF",                             * css background color property.
                        "label": "",                                   * write heading of lable.
                        "description": "",                             * description of widget.it is null for now.
                        "data": [                                      * data is a inner data type array value inside widget.
                            {
                                "type": "",                            *contains defualt types.
                                "options": [                           * This is dropdown selected list item.this is array type value.
                                    "Today",
                                    "Yesterday",
                                    "This week",
                                    "Last 7 days",
                                    "Last week",
                                    "Last 14 days",
                                    "This month",
                                    "Last month",
                                    "Last 30 days"
                                ],
                                "default": "This week"                  * This is default selected value.      
                            }
                        ]
                    }
                }
            ]
        },
        {
            "columns": [                                                * This is the second column. This is another array type column.
                { 
                    "colxs": "12",                                      *-It occupies 100% width and displays on a mobile device.       
                    "colmd": "4",                                       *-It occupies 33% width and displays on a laptop device.
                    "collg": "4",                                       *-It occupies 33% width and displays on a desktop device.
                    "widget": {                                         * This is object type widget inside column.use for ui binding purpose.
                        "type": "Card",                                 * widget type is card.
                        "icon": "fa fa-user-o",                         * card user icon.
                        "bgColor": "#277745",                           * card background color property.
                        "label": "Total Contacts",                      * heading on cards.
                        "description": null,                            * description nouthing.
                        "data": {                                       * widget contains data as a inner object.
                            "id": "dbcfffca-ff02-8fce-6085-a00bac831bfc"* id for unique identification.
                            "queryType": "",                            * queryType either class or function.
                            "class": "crm_Contact",                     * use class type query.class is crm_Contact.
                            "query": "count=1",                         * show current user count.
                            "key": "count"                              * key as a count.
                        },
                        "filter": {                                     * this is another object type value inside widget.
                            "queryType": "function",                    * This is  queryType is a function.
                            "class": "functions/UniqueQuery",           * class type identification either class or function.
                            "query": "{\n    \"condition\": \"match={'updatedAt':{#filterCondition#}}&group=
                                 {'objectId':null,'Total':{'$sum':1}}&project= 
                              {'objectId':1,'Total':1}\",\n    \"className\": \"crm_Contact\"\n}",    
                                                                        * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.

                            "key": "Total"                              * key as a total.
                        }
                    }
                },
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device.                                                
                    "colmd": "4",                                       * -It occupies 33% width and displays on a laptop device.
                    "collg": "4",                                       * -It occupies 33% width and displays on a desktop device.
                    "widget": {                                         * This is object type widget inside columns array.
                        "type": "Card",                                 * widget type is card.
                        "icon": "fa fa-money",                          * card use icon as a money.
                        "bgColor": "#ffd107",                           * background color property.
                        "label": "Total Deals",                         * lable name.
                        "description": null,                            * description is null.
                        "data": {                                       * widget contains inner array is data.
                            "id": "xyValue",                            * unique id for data.
                            "queryType": "",                            * show queryType as a class or function.
                            "class": "crm_Deal",                        * class name is crm_Deal.
                            "query": "count=1",                         * money cards count.
                            "key": "count"                              * key as a count.
                        }
                    }
                },
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device. 
                    "colmd": "4",                                       * -It occupies 33% width and displays on a laptop device. 
                    "collg": "4",                                       * -It occupies 33% width and displays on a desktop device. 
                    "widget": {                                         * This is object type widget inside columna array.
                        "type": "Card",                                 * widget type is  card.
                        "icon": "fa fa-book",                           * widget use facebook icon.
                        "bgColor": "#17a2b8",                           * css background color property,
                        "label": "Total Calls",                         * headings of the label in cards.
                        "description": null,                            * description are nothing.
                        "data": {                                       * widget uses frist object as a data.
                            "id": "312dde34-cda8-58a8-34ee-25dcc10a9ffb"* id for unique identification.
                            "class": "crm_Call",                        * class uses here crm_Call.
                            "query": "count=1",                         * query count is equle to one.
                            "key": "count"                              * key as a count.
                        },
                        "filter": {                                     * Main purpose for filter data. the widget uses the second object as a filter.
                            "queryType": "function",                    * queryType is function.
                            "class": "functions/UniqueQuery",           * class use as a function.
                            "query": "{\n    \"condition\": \"match={'updatedAt':{#filterCondition#}}&group={'objectId':null,'Total':{'$sum':1}}&project={'objectId':1,'Total':1}\",\n    \"className\": \"crm_Call\"\n}",       
                                                                        * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.
                            "key": "Total"                             * here key as a total.
                        }
                    }
                }
            ]
        },
        {
            "columns": [                                                * This is the third column used as an array type.
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device. 
                    "colmd": "6",                                       * -It occupies 50%  width and displays on a laptop device. 
                    "collg": "6",                                       * -It occupies 50% width and displays on a desktop device. 
                    "col": "12",
                    "widget": {                                         * This is object type widget inside columns array.
                        "type": "chart",                                * widget type is chart.
                        "charttype": "Line",                            * charttype is Line.
                        "label": "Sales",                               * label for heading.
                        "y-axis-label": "Average Sales",                
                        "x-axis-label": "Date",
                        "fill": false,                                  * It takes the boolean type of value either true or false.              
                        "lineTension": 0.1,                             * Bezier curve tension of the line.
                        "backgroundColor": "rgba(75,192,192,0.4)",      * This is the CSS property of background color.
                        "borderColor": "rgba(75,192,192,1)",            * This is the border-color property of CSS .use to give color on a border.
                        "borderCapStyle": "butt",                       * The ends of lines are squared off at the endpoints. Default value.
                                                                            ex:ctx.lineCap = "butt" || "round" || "square";
                        "borderDash": [],                               * You can specify border length & spacing. E.g borderDash: [10,5].
                        "borderDashOffset": 0,                          * It take alwase defualt value as 0.0
                                                                            ex:ctx.lineDashOffset = value; 0.0
                        "borderJoinStyle": "miter",                     * There are three possible values for this property: "round", "bevel", and 
                                                                            "miter". The default is "miter".

                        "pointBorderColor": "rgba(75,192,192,1)",       * The border color for points.
                        "pointBackgroundColor": "#fff",                 * The fill color for points.
                        "pointBorderWidth": 1,                          * The width of the point border in pixels.
                        "pointHoverRadius": 5,                          * The radius of the point when hovered.
                        "pointHoverBackgroundColor": "rgba(75,192,192,1)* Point background color when hovered.
                        "pointHoverBorderColor": "rgba(220,220,220,1)", * Point border color when hovered.
                        "pointHoverBorderWidth": 2,                     * Border width of point when hovered.
                        "pointRadius": 1,                               * The radius of the point shape. If set to 0, the point is not rendered. 
                        "pointHitRadius": 10,                           * The pixel size of the non-displayed point that reacts to mouse events.
                        "description": "",                              * description is blank.
                        "data": [                                       * widget contains data is a inner array .
                            {
                                "id": "xyValue",                        * id must be unique.
                                "class": "functions/UniqueQuery",       * use class type is function.
                                "displayField": [                       * data array contains displayField as a nested array.
                                    {
                                        "x": "objectId",                * for x - axis is objectId.
                                        "y": "Total"                    * for y - axis is  Total.
                                    }
                                ],
                                "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#','TxnStatus':'Success'}&group={'objectId':{'$dayOfMonth':'$StartDate'},'Total':{'$sum':'$Price'}}&project={'objectId':1,'Total':1,'StartDate':1}\",\n    \"className\": \"elearning_Subscriptions\"\n}"                                        
                                                                        * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.
                            }
                        ]
                    }
                },
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device.              
                    "colsm": "6",                                       * -It occupies 50% width and displays on a tablate device. 
                    "colmd": "6",                                       * -It occupies 50% width and displays on a laptop device. 
                    "collg": "6",                                       * -It occupies 50% width and displays on a desktop device. 
                    "widget": {                                         * This is object type widget inside column.
                        "type": "chart",                                * widget type is chart.
                        "charttype": "Bar",                             * charttype is bar.
                        "label": "Users",                               * label as a users.
                        "y-axis-label": "No.of Users",                  * -The label is present on the y-axis.
                                                                             ex: No.of Users.
                        "x-axis-label": "User Types",                   *  -The label is present on the x-axis.
                                                                             ex: User Types

                        "backgroundColor": "#FF6384",                   * The bar background color.
                        "borderColor": "rgba(255,99,132,1)",            * The bar border color.
                        "borderWidth": 1,                               * The bar border width (in pixels).
                        "hoverBackgroundColor": "rgba(255,99,132,1)",   * The bar background color when hovered.
                        "hoverBorderColor": "rgba(255,99,132,1)",       * when The bar border color when hovered.
                        "description": "",                              * description is empty.
                        "data": [                                       * widget contains array as a data.
                            {
                                "id": "xyValue",                        * data contains unique id.
                                "class": "functions/UniqueQuery",       * class as a function.
                                "displayField": [                       * data contains nested array is a displayField.
                                    {
                                        "x": "name",                    * for x-axis name.
                                        "y": "Total"                    * for y-axis total.
                                    }
                                ],
                                "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#'}&group={'objectId':'$IsPaid','Total':{'$sum':1},'IsPaid':{'$first':'$IsPaid'}}&project={'name':{'$cond':[{'$eq': ['$IsPaid',true]},'Paid','Free']},'Total':1,'IsHepaid':1}\",\n    \"className\": \"elearning_Customer\"\n}"                              
                                                                       * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.
                            }
                        ],
                        "filter": {                                     * It is used to filter data. the widget contains another object type is filter.
                            "id": "xyValue",
                            "class": "functions/UniqueQuery",           * class type as a function
                            "displayField": [                           * filter object contains nested array is a displayField.
                                {
                                    "x": "name",                        * name for x-axis.
                                    "y": "Total"                        * total for y-axis
                                }
                            ],
                            "query": "{\n    \"condition\": \"match={'AppId':'#AppId.objectId#','updatedAt':{#filterCondition#}}&group={'objectId':'$IsPaid','Total'{'$sum':1},'IsPaid'{'$first':'$IsPaid'}}&project{'name'{'$cond'[{'$eq'['$IsPaid',true]},'Paid','Free']},'Total':1,'IsHepaid':1}\",\n    \"className\": \"elearning_Customer\"\n}"
                        }                                               * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.
                    }
                },
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device. 
                    "colmd": "4",                                       * -It occupies 33.33% width and displays on a labtop device. 
                    "collg": "4",                                       * -It occupies 33% width and displays on a desktop device. 
                    "widget": {                                         * This is object type widget inside columns array.
                      "type": "chart",                                  * widget type is chart.
                      "charttype": "Pie",                               * charttype is Pie.
                      "label": "Student Pie Graph",                     * label for Pie .main heading of the pie.
                      "backgroundColor": [                              * display  backgroundColor css property.this is array type value.
                        "#FF6384",
                        "#36A2EB",
                        "#FFCE56",
                        "#FFDE26",
                        "#FFCE34",
                        "#FFEE67"
                      ],
                      "hoverBackgroundColor": [                         * The Pie background color when hovered.this is array type value.
                        "#FF6384",
                        "#36A2EB",
                        "#FFCE56",
                        "#FFDE26",
                        "#FFCE34",
                        "#FFEE67"
                      ],
                      "description": "",                                * description is null.
                      "data": [                                         * widget contain data as a array.
                        {
                          "id": "xvalue",                               * for unique identification.
                          "class": "w_Student",                         * Show w_Student class info.
                          "displayField": [                             * this is the array inside the data.
                            "Name"                                      * It contains a Name.
                          ],
                          "query": "keys=Name"                          * query keys equle to Name.
                        },
                        {
                          "id": "yvalue",                               * unique id. this is another record of an object.
                          "class": "w_Student",                         * Show w_Student class info.
                          "displayField": [                             * this is the array inside the data.
                            "Marks"                                     * It contains a Marks.
                          ],
                          "query": "keys=Marks"                         * query keys equle to Marks.
                        }
                      ]
                    }
                  }            
            ]
        },
        {
            "columns": [                                                * This is the next column use as an array type.                                                                                                 
                {
                    "colxs": "12",                                      * -It occupies 100% width and displays on a mobile device. 
                    "colmd": "6",                                       * -It occupies 50% width and displays on a laptop device. 
                    "collg": "6",                                       * -It occupies 50% width and displays on a desktop device. 
                    "widget": {                                         * This is object type widget inside column array.
                        "type": "table",                                * widget type is table.
                        "tabletype": "basic",                           * tabletype is basic.
                        "columnlabels": [                               * It contains columnlabels is a first array .
                            {                                           * this is the first record.
                                "displayValue": "Task Name",            * displayValue is a Task Name.
                                "columnValue": "TaskName"               * columnValue is a TaskName.
                            },
                            {                                           * This is the second record.
                                "displayValue": "Related To",           * displayValue is a Related To.
                                "columnValue": "RelatedTo.Name"         * columnValue is a RelatedTo.Name.
                            },
                            {                                           * This is the third record.
                                "displayValue": "Due Date",             * displayValue is Due Date.
                                "columnValue": "DueDate.iso",           * columnValue is DueDate.iso.
                                "format": "ddmmyy"                      * format is ddmmyy.
                            },
                            {                                           * This is the fourth record.
                                "displayValue": "Is Completed",         * displayValue is displayValue.
                                "columnValue": "IsCompleted"            * columnValue is IsCompleted.
                            },
                            {                                           * This is the fifth record.
                                "displayValue": "Owner",                * displayValue is Owner.
                                "columnValue": "Owner.FirstName"        * columnValue is Owner.FirstName
                            }
                        ],
                        "bgColor": "#FF5370",                           * bgColor is background color.
                        "label": "My Tasks",                            * label is My Tasks.
                        "description": "",                              * description is null.
                        "data": [                                       * data is an inner array of widgets. 
                            {
                                "id": "primaryvalue",                   * id should be unique.
                                "class": "crm_Task",                    * class name is crm_Task.
                                "query": "where={\"Owner\":{\"$inQuery\":{\"where\":{\"UserId\":{\"$inQuery\":{\"where\":{\"objectId\":\"#ucerId#\"},\"className\":\"_User\"}}},\"className\":\"crm_Users\"}}}&order= -updatedAt&limit=10&keys=TaskName,RelatedTo.Name,IsCompleted,DueDate,Owner.FirstName"
                            }                                           * query:- selected dropdown value replace with #filterCondition# and other start 
                                                                                  with and end with # value 
                                                                                  replace with that value from extended class.
                        ]
                    }
                },
                {
                    "colxs": "12",                                      * It occupies 100% width and displays on a mobile device.                                               
                    "colmd": "6",                                       * It occupies 50% width and displays on a laptop device. 
                    "collg": "6",                                       * It occupies 50% width and displays on a desktop device. 
                    "widget": {                                         * This is object type widget inside column array.
                        "type": "report",                               * widget type is report.
                        "reportId": "XoQPZwYbjT",                       * reportId is  XoQPZwYbjT.   
                        "filterKey": "createdAt"                        * filterKey is createdAt.
                    }
                },
                {
                    "colxs": "12",                                     * It occupies 100% width and displays on a mobile device. 
                    "colmd": "6",                                      * It occupies 50% width and displays on a laptop device. 
                    "collg": "6",                                      * It occupies 50% width and displays on a mobile device. 
                    "widget": {                                        * This is object type widget inside column array.
                      "type": "List",                                  * widget type is List.                                  
                      "bgColor": "#FF5370",                            * bgColor sets background color.
                      "label": "Pune Location Student List",           * label means info related that particular field.
                      "description": "",                               * description is null.
                      "data": [                                        * data is inner array of widget.
                        {
                          "id": "primaryvalue",                        * id must be uniqe.
                          "class": "w_Student",                        * class name is w_Student.
                          "displayField": [                            * displayField is a array type value inside data array.
                            "Name"                                     * display name.
                          ],
                          "query": "where={\"Name\": {\"$select\": {\"query\": {\"className\": \"w_Student\",\"where\": {\"City\": \"Pune\"}},\"key\": \"Name\"}}}&keys=Name"
                        }
                      ]
                    }
                  }
                ]
              }
            ]
        }
    ]
  
}

   


