# 서비스 시작 명령

### FTP
service vsftpd start

### 아파치 시작
service httpd start

### mysql 시작
* /opt/mysql/support-files/mysql.server start
> 재시작시에는 끄고 시작해야 함.
* /opt/mysql/support-files/mysql.server stop

### 메일 서버
/etc/init.d/sendmail start
service sendmail start


# 기본 명령

### cp 복사

y | cp /a /b
> over write 명령에 모두 yes 처리

cp -v /a /b
> 진행상황을 보여주며 복사하기

cp -g /a /b
> 진행상황을 Progress bar로 표현

cat /etc/passwd
> 사용자 폴더 위치 확인

# Apache

### 아파치 설정 파일 위치 찾기
httpd -V | egrep "(HTTPD\_ROOT|SERVER\_CONFIG\_FILE)"

### 아파치 설정 파일
/opt/apache/conf/httpd.conf
> 도메인 주소와 폴더 접속 권한 설정이 포함되어 있음


# Database


### 데이터베이스 백업
mysqldump --databases ntf -uroot -p > db_backup.sql
> 데이터베이스 이름까지 같이 백업 (DB 이름을 다르게 복원할 경우 이 명령어를 사용하지 않아야 한다.)

mysqldump -uroot -p ntf > dump.sql
> 데이터베이스 이름을 다르게 백업할 경우 사용

### 데이터베이스 복원
mysql -uroot -p hfs < dump.sql
> 데이터베이스 복원 명령

### 도메인 변경시 내용 변경
외부 페이지 파일 절대 위치 변경
UPDATE xe_module_extra_vars SET value = REPLACE(value, '/home/ntf/', '/data/hfs/');
> xe_module_extra_var 테이블에서 vale 컬럼에서 '/home/ntf/'를 검색해서 '/data/hfs/'로 변경하라
본문 내용에서 도메인 주소 변경
UPDATE xe_comments SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_document_extra_vars SET value = REPLACE(value, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_documents SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_faq_questions SET answer = REPLACE(answer, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_lang SET value = REPLACE(value, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_layouts SET extra_vars = REPLACE(extra_vars, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_member_message SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');

UPDATE xe_layouts SET url = REPLACE(url, 'notifier.co.kr', 'honeywellfire.co.kr');




# PHP

### ini 파일 위치 찾기
php --ini | grep php.ini
vi /opt/php/lib/php.ini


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

i: 삽입  
q: 종료
wq: 저장하고 종료
set number: 행중 표시