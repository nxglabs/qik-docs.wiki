App creator documentation:

When we login on app creator using email and password first-time load the Super Admin screen:
When we want to create a new app then click on Create new:
Then load the following menus:
1) App info
2) Classes
3) Screens
4) Menus
5) Role settings
6) Logic 

Click on 1) **App info menu**
          a) Enter App Name: This is a mandatory field
            This is the name of our application, which is unique throughout the system and is used as a prefix for all classes in the app. 
             e.g."eLearning_Customer, elearning_User".
          
          b) Enter App Title: This is a mandatory field.
                 Ex: eLearning,CRM,test,default,hafele
         
          c) Meta Description: This is an optional field
             describe our application visible to Search Engines,
          
          d) version: Enter version name
             It maintains the current version of our application, it should be updated whenever we do feature/fixes update in the application 
          
          e) Facebook App ID: This is an optional field
          
          f) Google Client ID: This is an optional field
         
          g) Role Name: role name denotes one of the roles available in our application.
             ex: Manager,Accountant,User etc.
              When we want to add multiple roles then click on the **Add** button.
          
          h) Base Url:baseurl is the parse server URL that is used to connect with react app. 
           Ex: value="https://server.qik.ai/app"
          
          i) Access Type: Either public or private.
            access-type decides whether to allow for sign up or not - If the access type is public then the user can do sign up - If the access type is private then the user can't do sign up. In this case, the admin has to add the account from the backend.
          
          j) Login Type : email-pass,mobile-pass,mobile-OTP
          
          k) Upload Logo *(Size 250 x 60 )No file chosen:
             This is the logo on the login page
          
          l) Upload Icon (Size (16 x 16) (32 x 32) (48 x 48) ):
             The icon will be shown on the browser tab "https://nxgcreator.s3.ap-south-1.amazonaws.com/QIK%20E-LEARNING_48x48.png" File extension:.png File size in px: 40 x 40 if fev_Icon field is empty then favicon Qik logo image(Q) is shown
          
          m) Upload Branding Image (Size 700 x 600 )
            Branding image will be shown at the right side of the login page only in desktop view. If the branding_image is not provided then default 
            image will be shown. Following are the parameters - file name : "login_img.svg" File extensions supported:.svg, .png, .jpg, .jpeg File size 
            in px: 691 x 586
            All the info fill successfully then click on the **Next** button.
            Then our app created successfully.
            Then go to again web apps and show our app. The name of the app is **CRM**
            Then click on the **edit** icon.
            Again show our app info. if we want to edit app info again then click on the edit icon.
            
            
             

Then go to Classes menu  2) **Classes**
                          On the basis of the app, we want to new create classes.
                          Ex: Class Name is Comapny.
                          When we want to create a new class then click on the **Add** button
                          Enter Class Name:ex:Comapny
                          Enter Field Name:ex: Name
                          Enter Data Type:ex: String
                          We want to add another field then click on the **Add new field** button.
                          Then click on the **create** button.
                          Our class created successfully.
                          ** When we create a new application, and if we want to do a login extended class is mandatory.**
                          In that extended class **TenantId** and **UserId** fields are also mandatory.
                          So we need to first upon creating extended class and in that extended class  **TenantId** and **UserId** fields are also there.
                          So first upon we have to create two classes one is the **Company** class and another one is the **ComapnyExtened** class.
                          We can also delete the class, see the class database information, and also set the read-write permission of that particular 
                          class.
                          
Then go to the Screens Menu 3) **Screens**
                            The screens section is divided into 3 types.
                               1) Form
                                  First upon click on the **plus** icon.
                                  Enter Form Title: DemoFrom
                                  Select Class: DemoClass
                                  Then click on the **Create** button.
                                  Then load the new screen.
                                  This screen is divided into three sections.
                                   a) Basic Fields
                                   b) Drop section
                                   c) From Properties

                                   a) Basic Fields
                                       a) Textbox:  
                                       b) Textarea
                                       c) Dropdown
                                       d) Checkbox
                                       e) Radio
                                       f) Image
                                       g) Hidden fields
                                       h) Autoincremennts
                                       i) Advancetextbox
                                       j) File
                                       k) Subfrom
                                       l) Folder
                                    
                                    a) Textbox:
                                    As per the class, selection drags the basic fields and drops them into the drop section.
                                    Ex: Name
                                    Drag Textbox and drop it into the drop section.
                                    Then click on that textbox drop section.
                                    Ex: Select Binding.
                                    Then go to the  c) from properties section and in under Binding section
                                    Select Binds To Fields of that particular class.
                                    Select Data Type.
                                    Then click on Basic Properties:
                                    Then select this property as per the requirement, Input 
                                    Type,Title,Placeholder,Maxlength,Autofocus,Enabled,Help_text,Description.
                                    Then click on the **Save** button.
                                    When we want to see a preview of that form then click on the **preview** icon.
                                    When we want to see a JSON Format of that form then click on the **Json** icon.
                                    When we want to see a history of that form then click on the **history** icon.
                                    Those all the changes are applied above all **Basic Fields**.
                                 
                                   b) Textarea: Same as the textbox.
                                  
                                   c) Dropdown: When we want to the dropdown section that time we can use dropdown fields.
                                     Click on select binding: 
                                     Click on Basic Properties:
                                     Select Binding type 1) Static: 
                                                            If the binding type is static then add the item customarily.
                                                            ex: fee type
                                                               paid, free
                                                               Add these two items customarily.

                                                         2) Dynamic:
                                                            If the binding type is dynamic then select our app name.
                                                            Then select class name.
                                                            Then select Display fields.
                                                            Then select Value Field*
                                                            Then click on the Ok button.
                                                            Then Write query:
                                                            ex:count=1
                                                         Then click on **save** button.

                                   d) Checkbox: The checkbox is the same as the dropdown.
                                   
                                   e) Radio: The radio button is the same as the dropdown.
                                   
                                   f) Image:
                                      Add file type: Jpg, Png
                                   
                                   g) Hidden field: Compalsary hidden field is a pointer type value.
                                      In the Hidden field, the select pointer type is true.
                                   
                                   h) Autoincrement: This is a decimal type value.it increments automatically.
                                   
                                   i) AdvancedTextbox: Select Component type
                                   
                                   j) File:Select Upload file/Regular type.
                                      Add file type
                                  
                                   k) Sub from Select binding type and data type and click on the Save button.
                                   
                                   l) Folder: 
                                      Select App list.
                                      Select class name
                                      select folder name
                                      select folder type
                                      select description
                                      select parent folder.
                                      select folder form.

                               2) **Report**
                                 Click on the plus icon on the report.
                                 Add the title of the report.
                                 Select class of report.
                                 Select report views either list or Kanban.
                                 Then click on the **create** button.
                                 Then load the report editing screen.
                                 The report is divided into two sections.
                                  Columns of that selected class and another one are dropable sections.
                                  Whatever field we want we can drop on that fields on the drop bale section.
                                  Then click on the **Done** button.
                                  Then load the new report screen.
                                  When we want to add a filter on the particular fields. then click on Add filter button.
                                  Then choose a field.
                                  Then choose Type,Textbox/Dropdown.
                                  Then enter the title.
                                  Then set a background color.
                                  Then add a placeholder.
                                  Then add whereConditions:
                                    ex:  "FristNmae": {
                                                     "#$regex": "#FristNmae#",
                                                      "#$options": "i"
                                                       }
                                  Then click on the **create query **button.
                                  Then click on the **submit** button.
                                  We want to see this report then click on the **save** button.
                                  Then click on the **preview** icon.
                                  Same as in the dropdown type:

                               3) Dashboard:
                                 Click on the plus icon.
                                 Add Title of the dashboard:
                                 Then click on the **Create** button.
                                 Then load the new screen.
                                 We can add bar Chart, Pie Chart, Line Chart, Card, Table, List in the dashboard.
                                 

                                 
                                
                                  


                                

                  

                                 

                                     

                                      
 


 
                                      
                                                        
                                  

                                     
                                    
 












                                    
                                    
                                    

                           
                                  


                                  
                                  

                            

                      
                          
.
 

                          


                          
                          
     
    



