#### 회의 중
![](https://docs.google.com/uc?id=0By-LAjdAhzNvRDVOdF9EMHNONGc)



![](https://docs.google.com/uc?id=0By-LAjdAhzNveTNQRFlKdkx6Ync)


```sql
Create Table COMMENT (
  commentId int unsigned PRIMARY KEY AUTO_INCREMENT,
  comentText varchar(255) Not Null,
  comentType char(1) Not Null,
  makeDate DATETIME Not Null,
  userId varchar(50) Foreign Key(),
  noteId int unsigned Foreign Key()
);

Create Table NOTE(
 noteId int unsigned PRIMARY KEY AUTO_INCREMENT,
 noteText text Not Null,
 createDate DATETIME Not Null,
 userId varchar(50) Foreign Key(),
 groupId int unsigned Foreign Key()
);

Create Table USER(
 userId varchar(50) PRIMARY KEY,
 userName varchar(50) Not Null,
 userPassword password Not Null,
 userImage BLOB,
 createDate DATETIME Not Null
);

Create Table GROUP(
 groupId char(5) PRIMARY KEY,
 groupName varchar(50) Not Null,
 groupCatptainUserId varchar(50) FOREIGN KEY,
 createDate DATETIME,
 isPublic boolean default false
);

Create Table GROUP_USER(
 userId varchar(50) FOREIGN KEY,
 groupId char(5) FOREIGN KEY
);
```