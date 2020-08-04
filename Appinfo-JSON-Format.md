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

* appname  - The display name of the client application to which this installation belongs.

* googleClietId - you can integrate Google sign-in into your website that allows your site visitors to login in one click.

* version       -The simplest thing to do is start your initial development release at 0.1.0 and then increment the minor version for each subsequent 
                 release.

*fbAppId       -Once you've registered your app, you can assign roles to anyone with a Developer Account who will be helping you with development

*baseurl       -Root url of our app.

*applogo       -Application  logo 

*accessType    -If type is  public then show create account permission otherwise doen't show any thing
                Application accesibility/ user Role (public/private).

*appTitle      -Application  title

*metaDescription - Description about application 
                  ex:  <meta name="description" content="application discriptions">

*branding_image - When we load the login page show it at the right side

*fev_Icon      -You can make a .png image and then use one of the following snippets between the <head> tags of your static HTML documents.
                ex:<link rel="shortcut icon" href="favicon.ico" type="image/x-icon">  

*defaultRole   -It has include all app role Ex: elearning_UAT Owner,Premium,owner,Support,Customer
                It has its own separate authentication
                As per the defaultRole is UAT Owner,Premium,owner,Support,Customer change its other functionality
                such as role,menuId,pageType,pageId,extended_class are changes as per defaultRole

*loginType     -login setup. (mobile-otp/email-password/email-otp),login with social account,

*domain        -It indicates application domain
                Domain names are used in various networking contexts and for application-specific naming and addressing purposes.
                To fetch appinfo JSON from database use domain name. e.g. https://server.qik.ai/app/classes/w_appinfo?where={"domain": "elearning"}


* settings - used for application roles, extended user class and user redirect page and page id after successfully login 

*role          -A relation to the set of roles whose user and role will inherit permissions granted to the containing role.

*menuId        -For display menus 
                ex:after login show dashaboard.
                In dashaboard show sidebar as  a menu

*pageType      -Which type of page we render at the load time of data.ex report,from,dashaboard

*pageId        -Main purpose for page  redirect 

*extended_class -defaultRole its depends on the extended_class. It would be cool if class props were passed down to extended objects via 
                 Parse.Object.extend().














