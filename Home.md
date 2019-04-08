# 서비스 시작 명령
~~~
# service httpd start
# service mysqld start
# service vsftpd start
# service sendmail start
# /etc/init.d/sendmail start
~~~

# Apache
## 아파치 설정 파일(httpd.conf) 위치 찾기
~~~
# httpd -V | egrep "(HTTPD\_ROOT|SERVER\_CONFIG\_FILE)"
 -D HTTPD_ROOT="/etc/httpd"
 -D SERVER_CONFIG_FILE="conf/httpd.conf"
~~~

# SQL
### SQL 버전
~~~
# mysql --version
~~~
### 백업 및 복원
~~~sql
> mysqldump --databases ntf -uroot -p > db_backup.sql
~~~
> 데이터베이스 이름까지 같이 백업 (DB 이름을 다르게 복원할 경우 이 명령어를 사용하지 않아야 한다.)
~~~sql
> mysqldump -uroot -p ntf > dump.sql
~~~
> 데이터베이스 이름을 다르게 백업할 경우 사용
~~~sql
> mysql -uroot -p hfs < dump.sql
~~~
> 데이터베이스 복원 명령

### 도메인 변경시 데이터베이스 검색 및 업데이트
외부 페이지 파일 절대 위치 변경
~~~sql
> UPDATE xe_module_extra_vars SET value = REPLACE(value, '/home/ntf/', '/data/hfs/');
~~~
> xe_module_extra_var 테이블에서 vale 컬럼에서 '/home/ntf/'를 검색해서 '/data/hfs/'로 변경하라
본문 내용에서 도메인 주소 변경
~~~sql
> UPDATE xe_comments SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_document_extra_vars SET value = REPLACE(value, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_documents SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_faq_questions SET answer = REPLACE(answer, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_lang SET value = REPLACE(value, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_layouts SET extra_vars = REPLACE(extra_vars, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_member_message SET content = REPLACE(content, 'notifier.co.kr', 'honeywellfire.co.kr');
> UPDATE xe_layouts SET url = REPLACE(url, 'notifier.co.kr', 'honeywellfire.co.kr');
~~~

# PHP
### php 버전 확인
~~~
# php -v
~~~

### 설정파일(php.ini) 파일 위치 찾기
~~~
# php --ini | grep php.ini
Configuration File (php.ini) Path: /etc
Loaded Configuration File:         /etc/php.ini
~~~
> post 파일 업로드 용량 설정

### phpMyAdmin 설정 파일
~~~
# vi /usr/share/phpmyadmin/config.inc.php
# vi /etc/httpd/conf.d/phpMyAdmin.conf
~~~
> Require all granted: 모든 요청 허용
> Order Deny,Allow
> Allow from All: 모든 접속 허용

# FTP
### 사용자 암호, 홈 폴더 위치
~~~
cat /etc/passwd
~~~

# 콘솔 기본 명령어
### 복사 명령: [[cp 명령|cp]]
~~~
# cp /a /b
~~~
> over write 명령에 모두 yes 처리해야 함.
~~~
# cp -v /a /b
~~~
> 진행상황을 보여주며 복사하기
~~~
cp -g /a /b
~~~
> 진행상황을 Progress bar로 표현
~~~
\cp
~~~
> 폴더 하위까지 복사할 때, 강제로 덮어씌우기 명령

### 파일 및 폴더 검색: [[find 명령|find]]
~~~
find / -name '*.pl'
~~~
> 루트부터 확장자명이 pl인 파일 검색 
~~~
find / -name '.bash*' -ls
~~~
> 파일 확장자 명이 bash로 시작하는 파일 검색, 검색 결과는 ls로 표기
~~~
find / -name 폴더명 -type d
~~~
> 폴더 찾기

### 과거 명령어 목록
~~~
# history
~~~

### 디스크 용량: [[df 명령어|df]]
~~~
df -h
~~~
> 사람(human)이 인지하기 쉽도록 표현

# VI 명령어
* i: 입력모드 시작
* ESC: 입력모드 종료
* q: 종료
* q!: 강제 종료 (저장하지 않음)
* wq: 저장하고 종료
* set number: 행 번호 표시
* /: 내용 검색
* u: 이전명령 취소 (undo)