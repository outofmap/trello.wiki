linux ubuntu (12.04.1 에서 실행함) 

##### nginx 설치 
````
sudo apt-get install nginx
````

##### nginx 실행테스트
````
sudo service nginx start //nginx 실행 명령어
//실행하고 나서 

curl http://localhost //welcome to nginx가 나오면 성공
````
##### tomcat: 8080 port로 배포되어있는 상태인지 확인하기 
````
jps -v
````
java process 확인하기 

##### nginx virtual host 설정
/etc/nginx/sites-available 에서 설정파일을 생성 
````
sudo vi /etc/nginx/sites-available/[project이름] 
````
파일에는 다음과 같이 설정 했음. 

````
server {
  location / {
	 proxy_redirect     off;
         proxy_set_header   Host             $host;
         proxy_set_header   X-Real-IP        $remote_addr;
         proxy_set_header   X-Forwarded-For  $remote_addr;

         proxy_pass http://localhost:8080;
	 charset utf-8;

         index index.jsp index.html;
  }
}
```` 
/etc/nginx/sites-enaled 디렉토리에서 우리가 만든 설정파일을 link하도록 하기 

* 원래 있던 default symbolic link를 삭제하기
````
sudo rm -rf default
````
* 새로운 sl생성 
pwd:  /etc/nginx/sites-enabled 에서 
````
sudo ln -s ../sites-available/[trello] [link이름]
````
ls -al 로 확인 해보면 아래와 같음. 
[link이름] -> ../sites-available/[trello] 

* 서버를 재 시작해야, 바꾼 설정파일을 적용해볼 수 있습니다. 
````
sudo nginx -s reload
````
정상적으로 서버가 재 시작 되었으면, 
80 포트로 브라우저에서 접속해도 서비스에 접근 할 수 있음! 

