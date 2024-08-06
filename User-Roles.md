## Purpose of User Roles

At times, we want to display different information to different types of users. Currently, we have separate surveys for parents and professionals. User roles help us manage that difference.

## Exisiting Roles

* Parent
* Professional
* User (Only if the user did not select a role -- can be used in local testing but should not appear on the site)

## Features

When the user has just registered, they will be redirected to the Role selection page to select a Role. Then,

* If the person **selected** a Role, then the Role will be recorded into the DynamoDB database in the User or User-dev table, and then the user will be redirected to the Tutorial page.
* If the person **did not** **select** a Role at that page (this means the user closed the window or intentionally leave the page by changing the URL), then this user will have the default role "User", and everytime this person login, it will redirect to the Role selection page until the person select a Role.
* If the person **already has a Role** and **select a Role again** (this means that this person intentionally enter the URL for the role selection page), then even if this person tries to change to another role, the role **will not change**. For example, if the user has a role "Parent", and the user entered the URL for role selection page and click on "Professional", then the user will still be "Parent". However, if the user's role is "User", that doesn't count as an role as it's just a default value, so the person will change to the role that he or she selects. We may want to modify this behavior at some point to allow only members of the research team to switch roles.

## How to retrive the Role of a user

In the code, simply just use the DynamoDB docClient.get() function, the example code can be seen at the app.js file, the basic format will be like:

```
var role = "User"; // Set the role variable with the default role "User"
var user_id = req.user.username;
var param = {
    TableName: usersTable,
    Key: {
        "user_id": user_id
    }
};
await docClient.get(param, async (err, data) => {
    if (err) {
        console.log(err);
    } else {
        role = data.Item.userRole;
    }
}).promise();
```

Then you can use the variable "role" to check which role is this user.