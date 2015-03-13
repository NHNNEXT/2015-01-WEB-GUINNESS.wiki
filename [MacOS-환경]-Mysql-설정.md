# MySQL 설치

.. 생략


# MySQL 한글 인코딩 설정

MySQL의 기본 인코딩은 Latin1 이다. (이유는 각자 찾아볼 것) 따라서 한글 데이터를 입력받고자 할때 mysql 커맨드 상에서 insert 구문을 이용해 입력하는 경우는 상관없지만 서버로부터 데이터를 받을때 한글이 깨지는 문제가 발생한다.(넷 상에서 꽤 많은 사람들이 이로 인해 고통을 받는다.)

이 문제를 해결하는 다음과 같은 두 가지 방법이 있다.  
1. 데이터베이스 또는 DB를 create할 때 character set을 설정해주는 방법.  
2. 설정파일을 건드려서 Mysql에서 기본적으로 utf8을 취급하도록 설정하는 방법.  


## 데이터베이스 또는 DB를 생성할때 캐릭터 셋을 개별 지정하는 방법.  
//생략




## my.cnf 파일을 통해 utf8을 기본 인코딩으로 취급하도록 설정하는 방법.  

*Mysql 설치경로가 /usr/local/mysql/ 인 상황을 가정한다.  

my.cnf의 위치는 다양할 수 있는데 기본적으로 다음의 순서에 따라 찾게된다.  
  
1. /etc/my.cnf  
2. /usr/local/mysql/my.cnf   
3. ~/my.cnf   
  
MySQL의 설치를 마치고 나면 기본적으로 /usr/local/mysql/my.cnf 가 생성되어 있다.  
하지만 왠일이지 이 설정파일에서 인코딩 설정을 집어넣으면 문제가 발생한다. (알수없는 이유 / 또는 오타 문제일수도...)  
  
우선 가장 안전한 방법은 /etc 에 my.cnf 를 생성하는 방법이다.  
이 방법의 장점은  
1. MySQL이 가장 먼저 접근하게 되는 path에 위치한다.  
2. my.cnf를 잘못건드려서 MySQL이 시동되지 않을 경우 급한 경우에 /etc 에 있는 my.cnf 를 삭제하거나 이름변경하여
   /usr/local/mysql/my.cnf 에 있는 설정파일로 구동할 수 있기 때문이다.  

먼저 /usr/local/mysql/support-files 에 있는 my-default.cnf 를 /etc 로 복사한다.  
  $sudo cp /usr/local/mysql/support-files/my-default.cnf /etc/my.cnf  
  
복사된 파일을 vi로 열어보면 많은 내용이 쓰여있는데 문서의 가장 아래에 다음과 같이 추가한다.  

[mysqld]  
character-set-server=utf8   
collation-server=utf8_general_ci   
 
init_connect=SET collation_connection=utf8_general_ci  
init_connect=SET NAMES utf8   
 
[client]  
default-character-set=utf8  
 
[mysql]   
default-character-set=utf8  
 
 
* MySQL이 동작중이면 MySQL을 재시동해야 설정이 적용된다.
* 기존에 생성된 DB/TABLE 의 설정이 변경되지는 않는다. 예를들어 default인코딩이 latin1일때 생성된 DB/TABLE 은 여전히 latin1 인코딩을 따른다.



# MySQL 실행을 위한 환경변수 설정  
  
다음과 같이 .profile 을 생성/열기 한다.  
  $sudo vi ~/.profile  
  
다음 내용을 추가한다.  
  export PATH=/usr/local/mysql/bin:$PATH  
  
커맨드창으로 이동하여 다음을 입력하여 환경변수에 추가 될수있도록 한다.  
  $source ~/.profile  
  
이제 다음과 같은 커맨드로 MySQL에 접근할 수 있다.  
  $mysql -uroot -p  
  
  
  

# MySQL Start / Stop / Restart 커맨드 설정
  
mac 환경에서 MySQL의 기본 구동커맨드는 다음과 같다.  
  
MySQL시작 : $sudo /usr/local/mysql/support-files/mysql.server start  
MySQL종료 : $sudo /usr/local/mysql/support-files/mysql.server stop  
MySQL재시작 : $sudo /usr/local/mysql/support-files/mysql.server restart  
  
무지막지하게 긴 커맨드를 입력하기엔 우리의 시간이 아깝다. alias 를 이용해 커맨드를 단순화 한다.  
  
다음과 같이 .bash_profile 을 생성/열기 한다.  
  $sudo ~/.bash_profile  
  
다음과 같이 입력한다.  
*alias 문법은 다음과 같다.  
  alias [대체할커맨드]='[기존커맨드]'  
  
alias mysqlstart='sudo /usr/local/mysql/support-files/mysql.server start'  
alias mysqlstop='sudo /usr/local/mysql/support-files/mysql.server stop'  
alias mysqlrestart='sudo /usr/local/mysql/support-files/mysql.server restart'  
  
이제 커맨드에서 다음과 같이 실행/종료/재시작 할 수 있다.  
MySQL실행 : $mysqlstart  
MySQL종료 : $mysqlstop  
MySQL재시작 : $mysqlrestart  

