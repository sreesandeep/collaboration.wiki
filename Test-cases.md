Module Name : 

S.No	Test Case ID	Description	Expected Result	Actual Result	Status(Pass/Fail)
1	Col_User_001	If the user click login without giving proper credentials	It should give message” Invalid credentials” and stay on the same login page	Yes, it is navigating to login page with error message	Pass
2	Col_User_002	If the user click login with giving proper credentials	It should login and navigate to User Homepage	Yes It is logging in and navigating  to User Homepage	Pass
3	Col_User_003	If the user click login with giving proper credentials and try to access admin pages	It should not login and display access denied page	Yes it is showing the access denied page displaying the access denied page	Pass
4	Col_User_004	If the User creates a blog and try to use it	It should be accessible unless admin approves the blog	Yes it is not accessible for the user before admin gives permission	Pass
5	Col_User_005	If the user register with proper mail id 	he should get a confirmation to his mail	Yes he is getting a confirmation mail with a hii message	Pass
6	Col_Admin_001	If the admin reject the blog	 When the user login, he should able to see the rejected blog with reason	The blog is displayed when user login, but he is not able see the reject reason	Fail
7	Col_Admin_002	If the admin wants to login as user with the userdetails	He should not be able to login as a user(Since his profile should be private)	Yes Admin cant access the userpage	Pass
8	Col_Admin_003	If the user registered himself as a user	Admin should have previlage  to make that user as a admin	Yes he can make user as admin	Pass
9	Col_Admin_004	If the users give abusive comments in forum	Admin should able to delete the comments	Yes he can delete	Pass

