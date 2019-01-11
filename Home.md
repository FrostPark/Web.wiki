# Apache

### 아파치 설정 페이지 위치
/etc/httpd/conf.d/httpd.conf
> 도메인 주소와 폴더 접속 권한 설정이 포함되어 있음

### 아파치 재시작
service httpd restart

# Database

### mysql 재시작
> 끄고 시작해야 함.
* /opt/mysql/support-files/mysql.server stop
* /opt/mysql/support-files/mysql.server start

### 데이터베이스 백업
mysqldump --databases ntf -uroot -p > db_backup.sql
> 데이터베이스 이름까지 같이 백업 (DB 이름을 다르게 복원할 경우 이 명령어를 사용하지 않아야 한다.)

mysqldump -uroot -p ntf > dump.sql
> 데이터베이스 이름을 다르게 백업할 경우 사용

### 데이터베이스 복원
mysql -uroot -p hfs < dump.sql
> 데이터베이스 복원 명령

# PHP

### ini 파일 위치 찾기
php --ini | grep php.ini

### php 설정 파일
vi /usr/share/phpmyadmin/config.inc.php

### phpMyAdmin 설정 페이지
vi /etc/httpd/conf.d/phpMyAdmin.conf
* Require all granted: 모든 요청 허용
* Order Deny,Allow: 모든 접속 허용
* Allow from All

### 과거 명령어 목록
history

### 용량
df -h
> 사람(human)이 인지하기 쉽도록 표현

# VI 명령어

I: 삽입  
Q: 종료