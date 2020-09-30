[[images/Logo-smaller.svg]]  
# Introduction  
Sweepi is a web application that will allow users to add/update/rate/sweep(delete)/view inventory items of their choice resulting in a more managed and well-tracked inventory space.  

# High-level requirements  
1. A *user* must be able to register himself  
2. A *user* must be able to register/add new items into his stash  
3. A *user* must be able to view his profile  
4. A *user* must be able to view their own stash  
5. A *user* must be able to update their already registered item  
6. A *user* should be able to rate their items on a scale from 1 to 5 stars  
7. A *user* must be able to sweep(delete) items  
8. A *user* should be able to see their historic data  
9. A *user* should be able to revert a deletion of an item  
10. A *user* should be able to add images for items  
11. A *user* should be able to remove images from items  
12. A *user* should be able to update images for items  
13. A *user* should be able to view their best rated items  
14. A *user* should be able to change rating of items  
15. A *user* should be able to search for specific items  
16. A *user* could be able to see their recommendations based on high rated and expired/deleted items  
17. A *user* should be able to be notified via a push notification when an item is about to expire  
18. A *user* will not be able to view other users  
19. A *user* will not be able to view statistics for most purchased items  
20. A *user* will not be able to view price on an item  
21. A *user* will not be able to comment on items  

# Rules  
1. Any of the added items must belong to one of the predefined categories  
2. A user account can only be made if a valid username (alphanumeric and underscores) and password (alphanumeric and OWASP Password Special Characters) are provided  
3. A *user* can only log into the system if their username and password match their initially given information  
4. A *user* can only add images of items that belong to one of the predefined categories  
5. Media can only be added if it is a valid URL or an uploaded file  
6. New items must have a category, name, date of purchase, expiry date (if applicable)