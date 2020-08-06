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




### Some important Notes


