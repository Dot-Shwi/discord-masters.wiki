# Course Page Basics 1.3: Setting up roles

After creating a server and setting the notification settings, the next thing to do is to setup your server roles. Roles are used to categorise the permissions and people in your server. Different roles can have different permissions and perks, and the roles can be given to any person to give said person the perks. For example, an "Admin" role would have administrator permissions, and it would be given ONLY to the server administrators such as the owner, and some trusty people. Usually, a person first gets promoted to "Trial Mods" or "Trial Staff". More on "Staffing" further in the course.

For now, just think of roles as perks.

So, to get started, you need to go back to the Server Settings. Just click on the top left Server name dropdown, and click "Server Settings".
Here, click on the "Roles" button on the left sidebar. That will bring up the roles screen.

![Roles tab](images/CP-B1/CPB1.3@1.png)

Here, click on "Create Role"

![Roles tab](images/CP-B1/CPB1.3@2.png)

This brings up the new role interface. You can see a "new role" created on the left, and its options on the right. The role below it that says "everyone" is the default role that sets permissions for everyone. First, we will set the "@everyone" permissions, so not everyone can do everything.

Click on "@everyone" on the left. Now, the right tab changes to permissions tab automatically, because that is the only thing we can change about the "@everyone" role.

All good servers need verification, to prevent bot raids and other malicious people. To do that, we need to remove permissions from @everyone, except the "View channels" and "Read message history" permissions.

![Roles tab](images/CP-B1/CPB1.3@3.png)

Click on "Clear permissions" and then turn on the "View channels" permission again. Then scroll down until you find "Read message history" and turn it on as well.

If you want some other permission for your new members, you can turn them on too. Just make sure not to give them any permissions to change other people's options, such as "Manage messages" or "Administrator".

Now, click on "Save changes"

Now that you've set default permissions, we're going to set up a new role.

## Setting up a new role

Switch back to the "new role" tab by clicking on "new role" on the left. You will still be on permissions tab. Switch over to "Display" on the top.

![Roles tab](images/CP-B1/CPB1.3@4.png)

Here, you can change the name of the role and the color. Right now, we're creating the default members role, which we will give to verified members later on when we setup the bots. Give it any color you want, and this color will be given to the user who has this role, and no role above it. So if there were suppose 2 roles that a user has, that looked like this:

```
Member
Cool Person
```

Then they will get the color of the role on top, i.e. "Member" role color.

Now also turn on the "Display role separate from online members." This will show the role in the user tab separate from normal people who have no role or have no role that displays separataly. Do NOT turn on "Allow anyone to mention". That is a recipee for disaster. That setting allows ANYONE to mention the entire role, which means anyone who has this role will get the notification. We do NOT want that.

Now that you've set up the display, we can move over to the "Permissions" tab. But, since we created this role before changing @everyone, it already has the default permissions we need. If, in case, it doesn't have the permissions, feel free to scroll down the permissions and check whichever ones you want all members to have.

Since we don't have any members in the server yet, we do not need to use the "Manage Members" tab.

And there you go! You've set up your first role as well as the default role!

## Giving people roles

There are two ways to give roles to your server members. \
A. [Give them manually](#manrole) \
B. [Give them automaically using bots (robots)](#autorole)

### <a name="manrole"></a>A. Give them manually

---

To give a role manually, save changes in settings tab and opt out of it (either by pressing the X button or pressing `Esc` key on your keyboard).

When you're on the homepage, look at the right side of the screen. You will see a Users tab that shows all the users **that can view the channel you are in**. Right now, you will see just your own name there. To give yourself, or any other person who might be on that list, a role, click on the person.

![Roles tab](images/CP-B1/CPB1.3@5.png)

This brings up their profile. Currently, it says "No roles". Click on the "+" icon there. That brings up a list of all the roles in your server. Notice how the "@everyone" doesn't show up. That's because "@everyone" is the default role that is given to everyone, but not shown in the roles list. You cannot remove the "@everyone" role from anyone.

Just click on the role you want to give to the member. For us, it's the "Members" role.

When you click on the role, you may notice that the user's name color changes, and they are moved from "Online" list to "Members" list, or another list with the name of the role you gave.

There you go, you've given a person their first role! Now you can repeat these steps as many times to create as many roles. We will go over roles again in the [Staff](#) part of this series.

### <a name="autorole"></a>B. Give them automatically using bots

---

To give a person, or persons, roles automatically, we can use bots. There are many countless bots you can invite to your server, and you can even make your own! In this series, we will use both.

For now, we will use the [Mee6](https://mee6.xyz/) bot for giving automatic roles. So, head on over to their website and login using your discord account. That will bring up your server list where you can invite the bot. Click on the one that has your server name and icon, and click on "Setup Mee6"

![Roles tab](images/CP-B1/CPB1.3@6.png)

This will open a new "Invitation" window which you can go through to invite the bot. At the end, there will be a bot captcha, after which the bot will be added to your server! Go ahead and create a "Bots" role in your server which has no permissions.

![Roles tab](images/CP-B1/CPB1.3@7.png)

In the left pan, you can drag and drop roles to rearrange them. Put the Bots role above Mee6. Then click on "Save changes" and exit out of the settings.

In your general channel, there will be a new message that says something like "Mee6 landed" or any other form. You can disable this in the settings overview (I'm sure you're smart enough to figure out the invitation message in the very first screen on the settings).

Head on back to the Mee6 website tab, and click on "Welcome".

![Roles tab](images/CP-B1/CPB1.3@8.png)

Here, you can choose to send a new message in a channel, or give a user new role on join. Since we don't have verification yet, but we want to keep it for future, we are going to give a new person the "Members" role.

So turn on the "Give a new role to users" option. It will open up a panel with the settings. Just click on the "+" button under "Roles to give" and select the "Members" role.

![Roles tab](images/CP-B1/CPB1.3@9.png)

We do not have server rules acceptance yet, so keep it unchecked for now and click "Save" in the bottom. Are we done yet? Well.. no.

Only accounts who have higher role than they are trying to give can give the role. Basically, you can only give the roles below your highest role to someone. So if someone has the following roles:

```
Moderator
Members
Cool Person
```

and the server roles are as follows:

```
Admins
Senior Mods
Moderator
Trial Staff
Members
Cool Person
```

That person can only give out the `Trial Staff`, `Members`, and `Cool Person` roles. So, we need to move the `Mee6` role on top of the `Members` role. By now, you know how to do that! Just drag and drop!

![Roles tab](images/CP-B1/CPB1.3@10.png)

Just save and you're done! You've successfully setup automatic role giving! Congratulations!

## What you learnt

- Changing role names and colors
- Changing role permissions
- Giving people roles
  - Giving roles manually
  - Giving roles using a bot
    - Inviting a bot to your server
    - Giving roles when a user joins
    - Rearranging roles to make sure the bot works

[Previous CP: CP-B1.2](https://github.com/Dot-Shwi/discord-masters/wiki/CP-B1.2--Creating-a-server) \
[Nect CP: CP-B1.4 (To add)](https://github.com/Dot-Shwi/discord-masters/wiki/)
