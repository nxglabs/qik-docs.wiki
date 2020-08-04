Appinfo JSON used for Application configuration setup. 


### JSON Format

```jsonc
{

    
    "appname": "elearning", // The display name of the client application to which this installation belongs.
    "version": "0.1", //The simplest thing to do is start your initial development release at 0.1.0 and then increment the minor version for each subsequent release.
//you can integrate Google sign-in into your website that allows your site visitors to login in one click.
    "googleClietId": "",
//Once you've registered your app, you can assign roles to anyone with a Developer Account who will be helping you with development
    "fbAppId": "",
//Root url of our app.
    "baseurl": "https://server.qik.ai/app",
//Application  logo 
    "applogo": "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING.png",
//If type is  public then show create account permission otherwise doen't show any thing
//Application accesibility/ user Role (public/private)
    "accessType": "public",
//Application  title
    "appTitle": "Elearning",
//Description about application
    "metaDescription": "",
// When we load the login page show it at the right side
    "branding_image": "",
//You can make a .png image and then use one of the following snippets between the <head> tags of your static HTML documents
    "fev_Icon": "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING_48x48.png",
//It has include 5 different defaultRole is UAT Owner,Premium,owner,Support,Customer
//It has its own separate authentication
// As per the defaultRole is UAT Owner,Premium,owner,Support,Customer change its other functionality
//such as role,menuId,pageType,pageId,extended_class are changes as per defaultRole
    "defaultRole": "elearning_owner",
//login setup. (mobile-otp/email-password/email-otp),login with social account,
    "loginType": "email-pass",
//It indicates application domain
    "domain": "elearning",
//
    "settings": [
        {
//A relation to the set of roles whose user and role will inherit permissions granted to the containing role.
            "role": "elearning_owner",
//for display menus ex:after login show dashaboard.In dashaboard show sidebar as  a menu
            "menuId": "WL9O5L4FKL",
//which type of page we render at the load time of data.ex report,from,dashaboard
            "pageType": "dashboard",
// main purpose for page  redirect 
            "pageId": "jwwykemK9N",
//defaultRole its depends on the extended_class. It would be cool if class props were passed down to extended objects via Parse.Object.extend().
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
* To fetch appinfo JSON from database use domain name. e.g. https://server.qik.ai/app/classes/w_appinfo?where={"domain": "elearning"}
* appname and domain name unique field in appname column
* baseurl - to get server side data
* accessType - to application permission (public/private)
* loginType - login setup. (mobile-otp/email-password/email-otp)
* settings - used for application roles, extended user class and user redirect page and page id after successfully login 
