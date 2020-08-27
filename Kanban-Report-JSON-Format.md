### Kanban report json format

```json

{
    "objectId": "GHIYBLSM8D",
    "kbTitle": "Akshat Electricles Invoice Tracker",
    "kbDescription": " Kanban List Report Filter",
    "rpType": "kanban",
    "bgColor": "#fff",
    "rows": [
        {
            "columns": [
                {
                    "colxs": "12",
                    "colmd": "12",
                    "collg": "12",
                    "widget": {
                        "type": "Kanban",
                        "class": "uat_Invoice",
                        "listfield": [
                            "stage"
                        ],
                        "data": [
                            {
                                "cardId": "objectId",
                                "cardNo": "invoice_no",
                                "cardtitlefield": "title",
                                "cardrighttitlefield": "invoice_date",
                                "carddescfield": "description",
                                "cardleftfooterfield": "amount",
                                "cardrightfooterfield": ""
                            }
                        ],
                        "query": "keys=stage,title,invoice_no,invoice_date,description,amount"
                    }
                }
            ]
        }
    ],
    "createdAt": "2019-11-01T09:57:55.455Z",
    "updatedAt": "2020-02-05T13:01:34.749Z"
}
```
    


