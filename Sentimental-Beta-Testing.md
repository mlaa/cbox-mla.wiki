#Sentimental Beta Testing

Thanks for helping to beta-test the latest version of _MLA Commons_! In the words of Frank O'Hara, I think you're great, and so does everyone else. Following is a short list of changes you'll see, and instructions for ways to try out these changes. Also, feel free to play around, and try anything else you can think of. Please note that anything you do on the test server will be lost when beta testing is over, and will not affect the live _Commons_ site, *except* for group membership changes. That's to say, if you join a discussion group or leave a committee on the test _Commons_, this will affect your actual membership to this organization in the member database, so make sure to revert any changes you make to your group membership.

## Changelog
_MLA Commons_ version 2.3.0 features a number of major changes. In order of importance, those include: 

 * Member names, titles, institutional affiliations, and email addresses are now dynamically synced with the member database. 
 * Live group and member syncing with a new major version of the [cbox-auth](https://github.com/mlaa/cbox-auth) plugin 
   - With the old system, member and group data was synced when users logged in. With the new system, this data is dynamically synced when loading a group or member page, for a maximum of once per hour. (That interval is configurable.)
 * A new theme has been written for official MLA blogs. 
 * Members can now invite non-contacts to newly-created groups, thanks to Boone's Invite Anyone plugin. 

## Beta Testing Instructions

### Test CBOX-Auth Functionality 
 
 * Log in. 
   - Were you able to log in? 
 * Visit your profile by clicking on your avatar on the right of the black toolbar. 
   - Notice that your title and institutional affiliation have probably changed to reflect what is in the member database. Does everything look OK? Abbreviations ("Mod Lang Assn") are to be expected. 
 * Join a committee or discussion group. Then visit the page for that group. 
   - Does what you see on the page (messages, buttons, etc.) seem appropriate to having just joined this group? That is, do you see a button "Leave Group" and a message saying that you have successfully joined the group? When you visit the tab "My Groups" in the Groups Directory, is your new group listed? 
 * Leave the committee or discussion group you just joined. 
   - Does everything look right? When you refresh your list of groups, is that group gone, as it should be? 
 * Visit another member's profile. 
   - Has their title and institutional affiliation been properly synced? (You can often tell because their affiliation has been changed from an unabbreviated to an abbreviated form.) 
 * Log out. 
   - Were you able to log out?

Please report any issues you find in [the cbox-auth issue tracker](https://github.com/mlaa/cbox-auth/issues).   

### Test the New CBOX-MLA-Blog Theme

 * Visit these pages: 
   - https://president.thoreau.mlacommons.org/  
   - https://execdirector.thoreau.mlacommons.org/  
   - https://executivecouncil.thoreau.mlacommons.org/  
   - https://convention.thoreau.mlacommons.org/  
   - https://news.thoreau.mlacommons.org/  
   - https://faq.thoreau.mlacommons.org/  
   - https://pmla.thoreau.mlacommons.org/  
 * Do you see any problems with the theme? Does it look or behave strangely in any way? Is the same content displayed as the current commons.mla.org version of that site?  

Please report any issues you find in [the cbox-mla-blog issue tracker](https://github.com/mlaa/cbox-mla-blog/issues).   

### Test "Invite Anyone" Functionality

 * On the Groups Directory, click "Create Group." 
 * On the last tab of the group creation process, called "Send Invites," try typing someone's name in the text entry box. Don't worry, this won't actually send that person an invite—email has been disabled on the test server. 
   - Does it autocomplete the person's name and username? 

Please report any issues you find in [the cbox-mla issue tracker](https://github.com/mlaa/cbox-mla/issues). 

## Thanks!

Thanks for helping to test the new version of _MLA Commons_! If you see any issues that don't fit anywhere else, feel free to add them to [the cbox-mla issue tracker](https://github.com/mlaa/cbox-mla/issues).
