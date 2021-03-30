### Title: Login and Register
**Actor**: User and admin

**Scenario:** 

1. Need valid email address
2. Valid phone number
3. If the system couldn’t find valid phone number and email address then recheck the whole process

****Exception:****

1. Many request at a time is not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error

**Precondition:**
1. Users have  stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English

**Post condition:**

1. **Successful:** User can login the web server.

2. **Unsuccessful:** User can’t register to check the server

3. **Exception:** Stay in the same page if possible.


### Title: Search Item
******Actor:****** User 

****Scenario:****
1. User have to type some letters of the desire item
2. If the desire item found, user can view the item information.
3. User can view the price.

**Exception:**
1. Many request at a time is not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error


**Precondition:**
1. Users have  stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English
4. User has to register on the system.
5. User have to logged into the system for search the item

**Post condition:**

1. Successful: User can search desire item successfully.
2. Unsuccessful: Due to server problem user couldn’t find the item.
3. Exception: Stay in the same page if possible.

## Title: Buy Item
**Actor:** User

**Scenario:**
1. User have to type some letters of the desire item
2. If the desire item found, user can view the item information.
3. User can view the price.
4. If the price is okay user buy the item

**Exception:**
1. Many request at a time is not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error
4. Item sold out

**Precondition:**
1. Users have  stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English
4. User have to logged into the system for search the item
5. Item should be enlisted on the server

**Post condition:**
1. Successful: User buy the item successfully.
2. Unsuccessful: Due to server problem user couldn’t buy the item.
3. Exception: Stay in the same page if possible.

## Title: Sell Item
**Actor:** User

**Scenario:**
1. User put the selling item on the server.
2. Different user can view the item information. 
3. User can put the price tag.
4. If the price is okay another user buys the item

**Exception:**
1. Many requests at a time are not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error

**Precondition:**
1. Users have stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English
4. User have to logged into the system for search the item
5. Item should be enlisted on the selling item.

**Post condition**
1. Successful: User successfully advertise the selling item.
2. Unsuccessful: Due to server problem user couldn’t post the sell item.
3. Exception: Stay in the same page if possible.

## Title: Item Details
**Actor: **User

**Scenario:**
1. User tell the condition of the product
2. User can put a picture of the product
3. User also tell the used time of the product  

**Exception:**
1. Many requests at a time are not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error

**Precondition:**
1. Users have stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English
4. User have to logged into the system to see the details of the item

**Post condition:**
1. Successful: User view the details of the item successfully.
2. Unsuccessful: Due to server problem user couldn’t view the details of the item.
3. Exception: Stay in the same page if possible.

## Title: Contact
**Actor:** User

**Scenario:**
1. User can call the seller
2. User can message the seller
3. User can email the seller
4. If there is a bug, user can report that too.

**Exception:**
1. Many requests at a time are not controllable for the server.
2. Too much user at a same time can cause server traffic
3. User Input error
4. User couldn’t find the seller phone number or email address.

**Precondition:**
1. Users have stable internet connection
2. Users have devices that support internet service.
3. Users can read and write English
4. User can send message 
5. User need to know how email works


**Post condition:**
1. Successful: User successfully contact with the seller. 
2. Unsuccessful: Due to server problem user couldn’t post the sell item.
3. Exception: Stay in the same page if possible.

## Title: Filter ad by category
**Actor:** Admin

**Scenario:**
1. Admin can categories items which are being to sell
2. Admin can delete selling advertisement
3. Admin can create new category for new items.

**Exception:**
1. Many requests at a time are not controllable for the server.
2. Admin Input error.
3. Because of server traffic admin could not login the server.

**Precondition:**
1. Admin have devices that support internet service.
2. Admin have internet connection.
3. Admin are familiar with web browsing and can interact with website.
4. Admin has to register on the system.
5. Admin have to logged into the system.
6. Admin knows database related work.

**Post condition:**
1. Successful: Admin successfully categories selling items. 
2. Unsuccessful: Due to server problem user couldn’t post the sell item.
3. Exception: Stay in the same page if possible.

## Title: Ban User
**Actor:** Admin

**Scenario:**
1. If user violate the rules of the server, admin can ban the user.
2. For giving fake sell post admin can ban user 
3. Admin can delete fake review.

**Exception: **
1. Many requests at a time are not controllable for the server.
2. Admin Input error.
3. Because of server traffic admin could not login the server.

**Precondition:**
1. Admin have devices that support internet service.
2. Admin have internet connection.
3. Admin are familiar with web browsing and can interact with website.
4. Admin has to register on the system.
5. Admin have to logged into the system.

**Post condition:**
1. Successful: Admin successfully ban user.
2. Unsuccessful: Due to server problem user couldn’t post the sell item.
3. Exception: Stay in the same page if possible.



