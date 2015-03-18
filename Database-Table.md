#### ERD
http://ondras.zarovi.cz/sql/demo/?keyword=guinness
![](https://docs.google.com/uc?id=0By-LAjdAhzNvVl9PbEt6SzluMGc)

#### 회의 중
![](https://docs.google.com/uc?id=0By-LAjdAhzNvRDVOdF9EMHNONGc)


```sql
Create Table COMMENT (
  commentId bigint PRIMARY KEY AUTO_INCREMENT,
  comentText text Not Null,
  comentType char(1) Not Null,
  createDate DATETIME DEFAULT CURRENT_TIMESTAMP,
  userId varchar2(50),
  noteId bigint,
  Foreign Key(userId) REFERENCES USER(userId),
  Foreign Key(noteId) REFERENCES NOTE(noteId),
  
);

Create Table NOTE(
 noteId bigint PRIMARY KEY AUTO_INCREMENT,
 noteText text Not Null,
 createDate DATETIME DEFAULT CURRENT_TIMESTAMP,
 targetDate DATETIME Not Null,
 userId varchar2(50),
 groupId char(5),
 Foreign Key(userId) REFERENCES USER(userId),
 Foreign Key(groupId) REFERENCES GROUP(groupId),
);

Create Table USER(
 userId varchar2(50) PRIMARY KEY,
 userName varchar2(50) Not Null,
 userPassword password Not Null,
 userImage BLOB,
 createDate DATETIME DEFAULT CURRENT_TIMESTAMP,
);

Create Table GROUP(
 groupId char(5) PRIMARY KEY,
 groupName varchar2(50) Not Null,
 groupCaptainUserId varchar2(50),
 createDate DATETIME DEFAULT CURRENT_TIMESTAMP,
 isPublic boolean default false,
 Foreign Key(groupCaptainUserId) REFERENCES USER(userId)
);

Create Table GROUP_USER(
 userId varchar(50),
 groupId char(5),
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