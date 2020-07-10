Appinfo JSON used for Application configuration setup. 


### JSON Format

<pre>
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
</pre>


### Some important Notes
* To fetch appinfo JSON from database use domain name. e.g. https://server.qik.ai/app/classes/w_appinfo?where={"domain": "elearning"}
* appname and domain name unique field in appname column
* baseurl - to get server side data
* accessType - to application permission (public/private)
* loginType - login setup. (mobile-otp/email-password/email-otp)
* settings - used for application roles, extended user class and user redirect page and page id after successfully login 
