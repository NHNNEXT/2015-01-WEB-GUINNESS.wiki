#### ERD
http://ondras.zarovi.cz/sql/demo/?keyword=guinness
![](https://docs.google.com/uc?id=0By-LAjdAhzNvVl9PbEt6SzluMGc)

#### 회의 중
![](https://docs.google.com/uc?id=0By-LAjdAhzNvRDVOdF9EMHNONGc)


```sql
Create Table COMMENT (
  commentId int unsigned PRIMARY KEY AUTO_INCREMENT,
  comentText varchar(255) Not Null,
  comentType char(1) Not Null,
  createDate DATETIME DEFAULT CURRENT_TIMESTAMP,
  userId varchar(50),
  noteId int unsigned,
  Foreign Key(userId) REFERENCES USER(userId),
  Foreign Key(noteId) REFERENCES NOTE(noteId),
  
);

Create Table NOTE(
 noteId int unsigned PRIMARY KEY AUTO_INCREMENT,
 noteText text Not Null,
 createDate DATETIME Not Null,
 targetDate DATETIME Not Null,
 userId varchar(50),
 groupId int unsigned,
 Foreign Key(userId) REFERENCES USER(userId),
 Foreign Key(groupId) REFERENCES GROUP(groupId),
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
 groupCaptainUserId varchar(50),
 createDate DATETIME Not Null,
 isPublic boolean default false,
 Foreign Key(groupCaptainUserId) REFERENCES USER(userId)
);

Create Table GROUP_USER(
 userId varchar(50) FOREIGN KEY,
 groupId char(5) FOREIGN KEY,
 Foreign Key(userId) REFERENCES USER(userId),
 Foreign Key(groupId) REFERENCES GROUP(groupId),
 Primary Key(userId, groupId)
);
```

---------------------------------------------------------
file로 실행하는 방법.(.sql로 저장할 것)

>source file_name
or
>\. file_name