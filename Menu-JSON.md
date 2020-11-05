Menu json format:

<pre>
{
    "menuTitle": "Default Menu",                                 * menuTitle means side bar menu.show defualt menu as a Dashboard.
    "menuType": "Side Menu",                                     * menuType is Side Menu,footer menu,nav menu,header menu etc.
    "menuItems": [                                               * menuItems is a array type value.
        {
            "icon": "fas fa-tachometer-alt",                     * This is the tachometer icon . show as a dashboard menu.
            "title": "Dashboard",                                * menu title is dashboard.
            "target": "_self",                                   * Opens the linked document in the same frame as it was clicked.
            "pageType": "dashboard",                             * pageType is dashboard.
            "description": "",                                   * description is null.
            "objectId": "qZtSD81EOc"                             * objectId is a unique identifier for each saved object.
        },
        {
            "icon": "fas fa-tachometer-alt",                     * This is the tachometer icon . show as a dashboard menu.
            "title": "Micro App",                                * menu title is dashboard.
            "target": "_self",                                   * Opens the linked document in the same frame as it was clicked.
            "pageType": "microapp",                              * pageType is dashboard.
            "description": "",                                   * description is null.
            "objectId": "http://google.in"                       * objectId is a unique identifier for each saved object.
        },
        {
            "icon": "far fa-address-card",                       * fa-address-card icon.
            "title": "Contacts",                                 * menu title is  Contacts.              
            "target": "_self",                                   * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                    * this page is not present anymore in our project.
            "description": "",                                   * description is null.
            "objectId": null,                                    * objectId is null
            "children": [                                        * This is the first children array inside menu items array.
                {
                    "icon": "far fa-smile",                      * smile icon.
                    "title": "New Contact",                      * title is New Contact.
                    "target": "_self",                           * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                          * pageType is form.
                    "description": "",                           * description is nothing.
                    "objectId": "vF79cnwFjW"                     * objectId is a unique identifier for each saved object.
                },
                {
                    "icon": "fas fa-book",                       * book icon.
                    "title": "Contacts Report",                  * title is Contacts Report.
                    "target": "_self",                           * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                        * pageType is report.
                    "description": "",                           * description is nothing.
                    "objectId": "XoQPZwYbjT"                     * objectId is a unique identifier for each saved object.
                }
            ]
        },
        {
            "icon": "far fa-building",                           * building icon 
            "title": "Companies",                                * title is Companies.
            "target": "_self",                                   * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                    * don't display any page.
            "description": "",                                   * description is nothing.
            "objectId": null,                                    * objectId is null.
            "children": [                                        * This is the second children array inside menu items array.
                {
                    "icon": "fas fa-address-card",               * address-card icon.
                    "title": "New Company",                      * title is New Company.
                    "target": "_self",                           * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                          * pageType is from.
                    "description": "",                           * description is nothing.
                    "objectId": "tAaoSzFlIr"                     * objectId is tAaoSzFlIr.
                },
                {
                    "icon": "fas fa-book",                      * book icon.
                    "title": "Companies Report",                * title is Companies Report.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                       * pageType is report.
                    "description": "",                          * description is nothing.
                    "objectId": "eJHzvUCef7"                    * objectId is eJHzvUCef7.
                }
            ]
        },
        {
            "icon": "fas fa-rupee-sign",                        * rupee-sign icon.
            "title": "Deals",                                   * title is Deals.
            "target": "_self",                                  * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                   * pageType is null.
            "description": "",                                  * description is nothing.
            "objectId": null,                                   * objectId is null.
            "children": [                                       * This is the third children array inside menu items array.
                {
                    "icon": "far fa-money-bill-alt",            * money-bill-alt icon.
                    "title": "New Deal",                        * title is New Deal.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                         * pageType is form.            
                    "description": "",                          * description is null.
                    "objectId": "VKHHAXx2Gu"                    * objectId is VKHHAXx2Gu.
                },
                {
                    "icon": "fas fa-book",                      * book icon.
                    "title": "Deals Report",                    * title Deals Report.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked
                    "pageType": "report",                       * pageType is report.
                    "description": "",                          * description is blank.
                    "objectId": "YWgYkMYEdK"                    * objectId is YWgYkMYEdK.
                }
            ]
        },
        {
            "icon": "fas fa-phone",                             * phone icon.
            "title": "Calls",                                   * title is Calls                    
            "target": "_self",                                  * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                   * pageType is null.
            "description": "",                                  * description is blank.
            "objectId": null,                                   * objectId is null.
            "children": [                                       * This is the fourth children array inside menu items array.
                {
                    "icon": "fas fa-phone-volume",              * phone-volume icon.
                    "title": "New Call",                        * title is New Call.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                         * pageType is form.
                    "description": "",                          * description is blank.
                    "objectId": "FLPsSjMuRe"                    * objectId is FLPsSjMuRe.
                },
                {
                    "icon": "far fa-address-book",              * address-book icon.         
                    "title": "Calls Report",                    * title is Calls Report.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                       * pageType is report.
                    "description": "",                          * description is blank.
                    "objectId": "JHmzrkxEg2"                    * objectId is JHmzrkxEg2.
                }
            ]
        },
        {
            "icon": "far fa-calendar-alt",                      * calendar-alt icon.
            "title": "Events",                                  * title is Events.
            "target": "_self",                                  * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                   * pageType is null.
            "description": "",                                  * description is blank.
            "objectId": null,                                   * objectId is null.
            "children": [                                       * This is the fifth children array inside menu items array.
                {
                    "icon": "fas fa-address-card",              * address-card icon.
                    "title": "New Event",                       * title is New Event. 
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                         * pageType is form.
                    "description": "",                          * description is blank.
                    "objectId": "G9lpDDGYIb"                    * objectId is G9lpDDGYIb.
                },
                {
                    "icon": "fas fa-book",                      * book icon.
                    "title": "Events Report",                   * title is Events Report.
                    "target": "_self",                          * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                       * pageType is report.
                    "description": "",                          * description is blank.
                    "objectId": "n6LnsSt4NW"                    * objectId is n6LnsSt4NW.
                }
            ]
        },
        {
            "icon": "fas fa-tasks",                            * tasks icon.
            "title": "Tasks",                                  * title is Tasks.
            "target": "_self",                                 * Opens the linked document in the same frame as it was clicked. 
            "pageType": null,                                  * pageType is null.
            "description": "",                                 * description is blank.
            "objectId": null,                                  * objectId is null.
            "children": [                                      * This is the six children array inside menu items array.
                {
                    "icon": "fas fa-check-double",             * check-double icon.
                    "title": "New Task",                       * title is New Task.
                    "target": "_self",                         * Opens the linked document in the same frame as it was clicked.
                    "pageType": "form",                        * pageType is form.
                    "description": "",                         * description is blank.
                    "objectId": "An8fn6V9m9"                   * objectId is An8fn6V9m9.
                },
                {
                    "icon": "fas fa-book",                     * book icon.
                    "title": "Tasks Report",                   * title is Tasks Report.
                    "target": "_self",                         * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                      * pageType is report.
                    "description": "",                         * description is blank.
                    "objectId": "VLEuRPhHPD"                   * objectId is VLEuRPhHPD.
                }
            ]
        },
        {
            "icon": "fas fa-cogs",                             * fa-cogs icon.
            "title": "Settings",                               * title is Settings.
            "target": "_self",                                 * Opens the linked document in the same frame as it was clicked.
            "pageType": null,                                  * pageType is null.
            "description": "",                                 * description is blank.
            "objectId": null,                                  * objectId is null.
            "children": [                                      * This is the seven children array inside menu items array.
                {
                    "icon": "fab fa-pied-piper-pp",            * pied-piper-pp icon.
                    "title": "Pipelines",                      * title is Pipelines.
                    "target": "_self",                         * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                      * pageType is report.
                    "description": "",                         * description is blank.
                    "objectId": "ChiLYlhkrl"                   * objectId is ChiLYlhkrl.
                },
                {
                    "icon": "fas fa-user-friends",             * user-friends icon.
                    "title": "Users",                          * title is Users.
                    "target": "_self",                         * Opens the linked document in the same frame as it was clicked.
                    "pageType": "report",                      * pageType is report.
                    "description": "",                         * description is blank.
                    "objectId": "vhiuKjTat1"                   * objectId is vhiuKjTat1.
                },
                {
                    "icon": "fas fa-cogs",                     * fa-cogs icon.
                    "title": "Config",                         * title is Config.
                    "target": "_self",                         * Opens the linked document in the same frame as it was clicked.
                    "pageType": "Setting V Menu",              * pageType is Setting V Menu.
                    "description": "",                         * description is blank.
                    "objectId": "IhNAz5DAvi"                   * objectId is IhNAz5DAvi.
                }
            ]
        },
        {
            "icon": "far fa-arrow-alt-circle-left",            * arrow-alt-circle-left icon.
            "title": "demo dashboard",                         * title is demo dashboard.
            "target": "_self",                                 * Opens the linked document in the same frame as it was clicked.
            "pageType": "dashboard",                           * pageType is dashboard.
            "description": "",                                 * description is blank.
            "objectId": "OY9F40XaJe"                           * objectId is OY9F40XaJe.
        }
    ]
}
<pre>