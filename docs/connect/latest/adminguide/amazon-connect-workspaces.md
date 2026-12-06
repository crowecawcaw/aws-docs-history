

# Set up workspaces

## What are workspaces?
<a name="what-are-workspaces"></a>

A workspace is a collection of user interface (UI) configurations that include:
+ Page layouts that you customize with the UI builder
+ Custom pages
+ Custom visual themes

## Create a workspace
<a name="create-a-workspace"></a>

Before you begin, make sure that your security profile has the **Users and permissions** - **Workspaces - Create** permission. For more information, see [List of security profile permissions in Connect Customer](security-profile-list.md).

**To create a workspace**

1. Log in to the Connect Customer admin website at https://{{instance name}}.my.connect.aws/.

1. On the navigation menu, choose **UI Management**, **Workspaces**.

1. Choose **Create workspace**.

1. For **Who is this workspace for?**, choose one of the following options. You can't change this setting after you create the workspace.
   + **Users in your contact center**: For agents, administrators, and other business users.
   + **Customers**: For your customers and other users outside your contact center. For instructions, see [Embed a workspace](embed-workspaces-customer-website.md).

1. For **Name**, enter a name for the workspace.

1. (Optional) For **Description** and **Title**, enter a description and a display title.

1. (Optional) If you chose **Users in your contact center**, for **Slug**, enter a unique identifier for the workspace URL. The slug must contain at least 3 characters and can't be in UUID format.

1. Choose **Save**. The workspace details page opens.

To add pages, assignments, a theme, and tags, see [Customize a workspace](#customize-a-workspace).

## Customize a workspace
<a name="customize-a-workspace"></a>

After you create a workspace for users in your contact center, customize it on the workspace details page. To open the page, choose **UI Management**, **Workspaces**, and then choose the name of the workspace.

To customize a workspace, your security profile needs the **Workspaces - Edit** permission. To add assignments, it also needs **Workspaces - Assign**. To change who sees the workspace, it also needs **Workspaces - Edit visibility**.
+ **Pages**: Choose **Add page** to add pages to the workspace. You can add the following types of pages:
  + Existing Connect Customer page: Choose from the list of Connect Customer pages that are powered by views.
  + Custom page: Enter a page name for the menu, a unique, user-friendly identifier (slug) for the URL, and the view that contains the page contents. You can add up to 17 custom pages to each workspace. For more information, see [Use views to create custom workspace pages](use-views-to-create-persona-based-workspace-pages.md).
+ **Assignments**: Choose who sees the workspace:
  + **Visible to all users**: Show the workspace to all users in the instance.
  + **Visible to assigned users**: Show the workspace only to specific users or routing profiles. To add users or routing profiles, choose **Add assignments**.
  + **Visible to no users**: Hide the workspace for testing, preparation, or retirement.
+ **Theme**: (Optional) Update the logo, font, and color scheme to match your branding. For more information, see [Customize the theme of a workspace](custom-theme.md).
+ **Tags**: (Optional) Choose **Edit** to add tags to the workspace.

After you save changes to a workspace, refresh your browser to see them.

## How workspaces relate to other assignments
<a name="how-workspaces-relate-to-other-assignments"></a>

Workspaces change which pages appear in the navigation menu and what content some pages show.

Two settings determine which pages each user sees:
+ Workspace assignment: Determines which pages powered by views appear in the navigation menu. Security profiles don't list custom pages or the home page, so security profile settings don't show or hide them. Some views contain components, such as third-party applications, that need their own security profile permissions. If a view opens but a component doesn't render, check that the user's security profile grants access to that component.
+ Security profile assignment: Determines which Connect Customer-managed pages that aren't powered by views appear in the navigation menu. To see which pages are powered by views, open a workspace and choose **Add page**. The list shows only pages powered by views.

Two other factors affect what users see:
+ Page content: Pages powered by views can show different content to different users. For example, the home page can show different content to Sales than it does to IT. Pages that aren't powered by views show the same layout and components to every user. Only permission-based elements differ, such as an **Add** button that appears only to users who have permission to add.
+ Granular access control: Use tag-based access control (TBAC) to limit who can view or edit individual workspaces. For example, you can hide the Security team's workspace from everyone outside that team.

## Best practices for workspaces
<a name="employ-best-practices"></a>

Test changes in a workspace that's visible only to assigned test users before you make it visible to more users.

You can delete a workspace only when it isn't assigned to any users. The rule keeps users from losing a workspace they're using.

## Access a workspace
<a name="access-a-workspace"></a>

Users see their assigned workspaces in the Connect Customer header. A user with one workspace sees it automatically. A user with more than one workspace can switch between them from the header, and the last-used workspace opens in the next session. Users without an assigned workspace see the default Connect Customer experience, including the default home page.