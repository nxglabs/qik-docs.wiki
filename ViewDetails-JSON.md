### VeiwDetail JSON

```yaml
{
    "objectId": "CzkMZevckz",
    "classname":"crm_Contact",

    "rows": [
        {
            "type": "HeaderPanel",
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "12",
                    "collg": "12",
                    "widget": {
                        "type": "HeaderTag",
                        "bgcolor": "#fff",
                        "label": "Contact Detail",
                        "description": "",
                        "data": null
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
                                "displayName": "Name",
                                "columnName": "#Title #Name",
                                "alignment": "center",
                                "class": "col-md-6",
                                "format": "",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "Mobile",
                                "columnName": "Mobile",
                                "alignment": "center",
                                "format": "",
                                "class": "col-md-6",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "Email",
                                "columnName": "Email",
                                "alignment": "center",
                                "format": "",
                                "class": "col-md-6",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "Option4",
                                "columnName": "Opt4",
                                "class": "col-md-6",
                                "format": "html",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "City",
                                "columnName": "City",
                                "alignment": "center",
                                "format": "",
                                "class": "col-md-6",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "State",
                                "columnName": "State",
                                "alignment": "center",
                                "format": "",
                                "class": "col-md-6",
                                "round": "",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "EmailOptOut",
                                "columnName": "EmailOptOut",
                                "alignment": "center",
                                "format": "boolean",
                                "class": "col-md-6",
                                "round": "",
                                "displayValue":{
                                    "true":"Active",
                                    "false":"In-active"
                                },
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            },
                            {
                                "displayName": "HTML Body",
                                "columnName": "",
                                "alignment": "center",
                                "format": "static",
                                "class": "col-md-6",
                                "round": "",
                                "htmlBody":"<p>other information</p>",
                                "fontsize": 12,
                                "bold": null,
                                "italic": null,
                                "bgcolor": "",
                                "fontcolor": ""
                            }
                        ],
                        "actions": [
                            {
                                "label": null,
                                "icon": "fa fa-pencil",
                                "btnCss": "btn btn-success btn-xs",
                                "actionType": "Edit",
                                "data": [
                                    {
                                        "formId": "vF79cnwFjW",
                                        "class": "crm_Contact"
                                    }
                                ]
                            },
                            {
                                "isBulk": false,
                                "isRowLevel": true,
                                "label": null,
                                "icon": "fa fa-trash",
                                "btnCss": "btn btn-danger btn-xs",
                                "actionType": "Delete",
                                "data": [
                                    {
                                        "class": "crm_Contact"
                                    }
                                ]
                            }
                        ]
                    }
                }
            ]
        }
    ],
    "appId": {
        "__type": "Pointer",
        "className": "w_appinfo",
        "objectId": "IRNNom0myf"
    },
    "vdTitle": "Testing Contact Detail",
    "vdDescription": "",
    "bgColor": "#fff",
    "allowExcelExport": false,
    "allowPrint": false
}

```

and add report json following action:
```yaml
{
    "label": null,
    "icon": "fa fa-eye",
    "btnCss": "btn btn-info btn-xs",
    "actionType": "Detail",
    "data": [
        {
            "viewId": "CzkMZevckz",
            "class": "crm_Contact"
        }
    ]
}
```