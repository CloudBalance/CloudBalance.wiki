User Problems we're solving: 

1. Finding files across multiple services
2. Organizing files across multiple cloud services, both for logical consistency and to stay within storage limits

Components:
oAuth for authentication (both for our service, as well as credentials for the two APIs we'll be using)

APIs: 
Google Drive
Dropbox

Basic UX: Single page app. 

Two choices for layout: side by side, or all in one nested tree on the left hand side. 
I think I prefer side by side. That way we can display nicely formatted summary stats for each service on top of their respective box. 

Search:
We'll have a single large search box at the top of the page. Need to figure out how to display the data this returns. 
  Highlight those files within existing tree
  Show a tree with only the files that match the search