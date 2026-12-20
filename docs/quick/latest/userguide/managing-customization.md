

# Managing customization in AWS Quick

With customization, you can make AWS Quick match your organization, on the AWS Management Console and on Quick consoles embedded in your application. You can set your brand, such as your logo and colors. You can also choose who can edit the system default chat agent, and whether links in chat responses are clickable. Some options are available only in the console and others only with the Quick API.

You can also do the following:
+ Customize the welcome content for new users. You can accept or decline the sample assets, the sample datasets and analyses that are added when a person signs in for the first time. You can also show or hide the default introductory videos, including the animation for new users and the tutorial videos on the AWS Quick home page.
+ Create and specify a default theme.
+ Customize dashboard report emails, pixel perfect report emails, and alert emails by editing the email template.

**Important**  
All customizations apply only to the AWS Region that you are using in the API or that is selected in the AWS Quick console. 

To check your Region setting, you can use one of the following procedures. 

**To check your AWS Region on the AWS Quick console**

1. Choose your profile icon to open the menu. 

1. View your current AWS Region, listed next to a location icon.

1. (Optional) Choose another AWS Region from the menu to change to that Region. Remember to change back after you are finished with customizations.

**To check your AWS Region using the AWS CLI**
+ On the command line, enter the following command and press Enter to view the current settings.

  ```
  aws configure list
  ```

  To reconfigure your default Region, use the `aws configure` command.

To keep your default Region, you can add the `--region` parameter to most CLI commands.

**Topics**
+ [Customizing your brand in AWS Quick](customizing-your-brand.md)
+ [Managing chat customization in AWS Quick](managing-chat-customization.md)