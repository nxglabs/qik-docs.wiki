Appinfo JSON used for Application configuration setup. 


### JSON Format

```jsonc
{

    
    "appname": "elearning", 
    "version": "0.1", 
    "googleClietId": "",
    "fbAppId": "",
    "baseurl": "https://server.qik.ai/app",
    "applogo": "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING.png",
    "accessType": "public",
    "appTitle": "Elearning",
    "metaDescription": "",
    "branding_image": "",
    "fev_Icon": "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING_48x48.png",
    "defaultRole": "elearning_owner",
    "loginType": "email-pass",
    "domain": "elearning",
    "settings": [
        {
            "role": "elearning_owner",
            "menuId": "WL9O5L4FKL",
            "pageType": "dashboard",
            "pageId": "jwwykemK9N",
            "extended_class": "elearning_Owner"
        },
        {
            "role": "elearning_Support",
            "menuId": "bJvPlHkjMs",
            "pageType": "dashboard",
            "pageId": "KrpC18ZHCG",
            "extended_class": "elearning_Owner"
        }
    ]
}
```


### Some important Notes

* app name        - This is the **name** of our application, which is **unique** throughout the system and can be used for prefix for all classes in 
                   the app. e.g."eLearning, elearning_User". 

* googleClietId - It is kind of authentication id which is used when we enable login via google account in our application
                - We can get this through our official Google API console credentials page(Need to generate if does not exist).
                - Expected in string type e.g.: "3e4rexcdf6yy6"

* version       - It maintains the current version of our application, it should be updated whenever we do feature/fixes update in the application
                - Usually, it is mentioned at the bottom of our application.
                - e.g. 0.1.0 after feature update it should be changed to **0.2.0**

* fbAppId       - It has to be a Facebook app id, we can get this through our official Facebook Developers apps page (Generate if does not exist).
                - It is used when we enable login via a Facebook account in our application.
                - Expected in string type e.g.: "r4er3e4rexcdf6yy6"


* baseurl       - baseurl is the parse server URL which is used to connect with react app.
                - e.g. "https://server.qik.ai/app"

* app logo       - This is the app logo "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING.png"
                  File extension:.png
                  File size in px: 250 x 60
                - The app logo is shown on the login page and in the header of our application.

* access-type    - access-type decide to allow for sign up
                - If the access type is public then the user can do sign up 
                - If the access type is private then the user can't do sign up 

* app title      - It used to show as website title, can see it on the browser tab
                - e.g. "Elearning"

* metaDescription - describe our application,  
                    required type: string
                    ex: "Web site created using create-react-app"

* branding_image - Branding image will be shown at the right side of the login page on desktop view.
                   If the branding_image is not provided then default image should shown with following must have
                   file name : "login_img.svg"
                   File extension:.svg
                   File size in px: 691 x 586

* fev_Icon       -The icon will be shown on browser tab "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING_48x48.png"
                  Our favicon is pencil image
                  File extension:.png
                  File size in px: 40 x 40
                  if fev_Icon field is empty then default browser icon is shown
                  
                  
* defaultRole   - In case of private access mode this field is ignored
                - When user do sign up/login into public access mode then default role get assigned.
                - As per the defaultRole is UAT Owner,Premium,owner,Support,Customer change its functionality
                - It has its own separate authentication
                - It has include all app role Ex: elearning_UAT Owner,elearning_Premium,elearning_owner,elearning_Support,elearning_Customer
                such as role,menuId,pageType,pageId,extended_class are changes as per defaultRole

* loginType     - login setup. (mobile-OTP/email-password/email-OTP), log in with a social account,

* domain        - It indicates application domain
                 Domain names are used in various networking contexts and for application-specific naming and addressing purposes.
                 To fetch app info JSON from database use domain name. e.g. https://server.qik.ai/app/classes/w_appinfo?where={"domain": "eLearning"}


* settings    -  It is an array of all available roles and corresponding parameters.
              -  Extends user class and user redirects after successfully login.
              -  e.g. [{role: "elearning_owner", menuId: "WL9O5L4FKL", pageType: "dashboard", pageId: "jwwykemK9N"}]

* role       - role name to decide the further representation of our application.
             - e.g. : role: "elearning_owner"

* menuId        - When a user logged into a specific role then the menu will be displayed accordingly 
                 e.g.: "WL9O5L4FKL"
                 

* pageType       - Which type of page we render at the load time of data.ex report,from,dashaboard
                e.g.: pagetype associated with pageId : { pageType: "dashboard", pageId: "jwwykemK9N"}

* pageId   - Once pageType is decided to be displayed it also required pages at the same time
              e.g.  pageId: "jwwykemK9N"

* extended_class - It shows derived role from like if the role is derived from Owner then accessibility to the application will change.
                   and if extended_class is derived from customer it has limited accessibility to the application.
                 -It contains additional information apart from the base class.
               e.g.: extended_class: "elearning_Customer"













