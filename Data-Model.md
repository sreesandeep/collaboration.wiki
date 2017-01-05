1.List of all the Modules:
1.Chat
2.Blog
3.Forum

2.List of Required Tables:
1.Register
2.Users
3.UserRole
4.Blog
5.Forum

3.Each Table Description:
                                     
                                   1.Register table
S.No	Field Name	Type	Null	Key	Default
1	ID	VARCHAR(255)	No	Primary	Null
2	ABOUT	VARCHAR(255)	Yes		Null
3	ADDRESS	VARCHAR(255)	Yes		Null
4	COUNTRY	VARCHAR(255)	Yes		Null
5	EMAILID	VARCHAR(255)	Yes		Null
6	LANGUAGE	VARCHAR(255)	Yes		Null
7	NAME	VARCHAR(255)	Yes		Null
8	PASSWORD	VARCHAR(255)	Yes		Null
9	SEX	VARCHAR(255)	Yes		Null
10	ZIPCODE	VARCHAR(255)	Yes		Null


                                    2.Users Table
S.No	Field Name	Type	Null	Key	Default
1	USERSID	INTEGER(10)	No	Primary	Null
2	ENABLED	BOOLEAN(1)	No		Null
3	PASSWORD	VARCHAR(255)	Yes		Null
4	USERNAME	VARCHAR(255)	Yes		Null


                                     3.User Role
S.No	Field Name	Type	Null	Key	Default
1	ROLEID	INTEGER(10)	No	Primary	Null
2	ROLE	VARCHAR(255)	Yes		Null
3	USERNAME	VARCHAR(255)	Yes		Null



                                              4.Blog
S.No	Field Name	Type	Null	Key	Default
1	BLOGID	INTEGER(10)	No	Primary	Null
2	BLOGDESC	VARCHAR(255)	Yes		Null
3	BLOGTITLE	VARCHAR(255)	Yes		Null
4	STATUS	VARCHAR(255)	Yes		Null


                                                                          5.Forum
S.No	Field Name	Type	Null	Key	Default
1	FORUMID	INTEGER(10)	No	Primary	NEXT VALUE FOR PUBLIC_SYSTEM_SEQUENCE
2	CATEGORY	VARCHAR(255)	Yes		Null
3	CREATIONDATETIME	TIMESTAMP(23)	Yes		Null
4	FORUMUSERNAME	VARCHAR(255)	Yes		Null
5	FORUMCONTENT	VARCHAR(255)	Yes		Null
6	FORUMTITLE	VARCHAR(255)	Yes		Null


4.X-MATRIX:
S.No	Name Of The Module	List Of Operations/Methods	Tables Involved
1	Register	register(), addPerson()	Register
2	Login	isValidUser()	Users,Userrole
3	Chat	chat(),sendMessage()	Users
4	Blog	bolgAdd(),blogSave(),viewBlog(),	Blog
5	Forum	forum(),forumView(),comment()	Forum,Comment
