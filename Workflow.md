#MLA Commons Workflow 
This document describes ideas for a development workflow for _MLA Commons_ using GitHub issues, optionally in conjunction with the [kanban board](http://en.wikipedia.org/wiki/Kanban_board) [waffle.io](http://waffle.io). Feel free to edit this document as you see fit. 

An aggregated list of open GitHub issues can be found [on the waffle board](http://waffle.io/mlaa/cbox-mla). Issues for individual repositories can be found on the issue trackers for those repositories (see "[Repositories](#repositories)" below), the most notable of which is at https://github.com/mlaa/cbox-mla/issues. 

##Prerequisites

 * A GitHub account. If you don't already have one, get one for free at https://github.com/join.  

##How to Create a New Issue
 
 * Click the blue button "Add Issue" at the top of the waffle.io board at https://waffle.io/mlaa/cbox-mla. 
 * Alternatively, visit https://github.com/mlaa/cbox-mla/issues/new, or the issue tracker for the appropriate repository (see "[Repositories](#repositories)," below). 
 * Add any applicable labels. See "[Labels](#labels)" below. 

##How to Vote for Issues

 * Click on any issue number (click the number itself). 
 * Add a comment with the text: `:+1`. This gets rendered as a thumbs-up icon. 
 * Better yet, add a comment explaining why you think the bug should be fixed, or why the new feature should be implemented. 

##How to Prioritize Issues

 * To mark an issue as high priority, click on that issue number, choose "Labels," and then add the label "priority." 
 * To mark an issue as normal priority, remove any `priority` or `wishlist` labels it might have. 
 * To mark an issue as low priority, assign the label `wishlist` to that item. 
  
See also "[Labels](#labels)" below. 

##How to Propose Issues to be Discussed in the Next Meeting 

 * Drag any issue to the waffle.io column "Meeting Agenda," creating the item first if necessary. 
 * Alternatively, add the label `meeting-agenda` to any item.  

##Labels

###These labels can help to categorize issues: 
 
 * `bug` - any problem with the site. 
 * `enhancement` - ideas for new features or other improvements to the site beyond the fixing of problems. 
 * `UI` - anything relating to user interface. Does a button look strange? Is some text wrapping in an unexpected way? These impact the user interface. 
 * `mobile` - issues related to the mobile design, or how the _Commons_ looks on phones and tablets (browser widths less than 768 pixels). 
 * `content` - changes that need to take place in the content of the site, usually by editing a component using the WordPress front-end interface. 

###These labels can be used to place issues in the workflow: 

(Alternatively, drag issues to the appropriate columns in waffle.io.)

 * `ready` - issues that have been confirmed and are ready for development. 
 * `onhold` - issues that are awaiting confirmation, discussion, or are contingent on fixing another issue first. 

###These labels can be used to prioritize issues: 

 * `priority` - issues with high priority. 
 * (no label) - issues of normal priority. 
 * `wishlist` - issues of low priority. 

###These labels can be used for invalid issues: 
 
 * `duplicate` - issues that are the same or very similar to other issues. 
 * `invalid` - issues that are in some way invalid. For instance, these could be issues that apply to previous versions of the _Commons_, or issues that aren't reproducible on any browser. 

###These labels can be used to mark issues for discussion: 

 * `meeting-agenda` - issues to be discussed in the next meeting. 
 * `question` - questions for discussion. 

##Repositories
Code for _MLA Commons_ components resides in a few different GitHub repositories. The "master" repository is (traditionally, at least) [cbox-mla](http://github.com/mlaa/cbox-mla). If you're unsure of where to add an issue, feel free to add it to [the issue tracker for cbox-mla](http://github.com/mlaa/cbox-mla/issues). If you want to get more specific, though, here's a list of _MLA Commons_ pages with their corresponding repositories: 

 * Group directory, member directory, main activity stream, everything else: [cbox-mla](http://github.com/mlaa/cbox-mla). 
 * Themes for FAQ, From the President, From the Executive Director, and other official MLA blogs: [cbox-mla-blog](https://github.com/mlaa/cbox-mla-blog). 
 * Portfolios (advanced profiles): [cac-advanced-profiles](http://github.com/mlaa/cac-advanced-profiles). 
 * Group docs: [buddypress-docs](http://github.com/mlaa/buddypress-docs). 
 * Group files: [bp-group-documents](https://github.com/mlaa/bp-group-documents). 
 * Login page: [cbox-auth](https://github.com/mlaa/cbox-auth). 
 * Admin bar: [mla-admin-bar](https://github.com/mlaa/mla-admin-bar). 
 * Profession theme: [profession-theme](https://github.com/mlaa/profession-theme) (private repository). 
