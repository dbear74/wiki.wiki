https://m.blog.naver.com/PostView.nhn?blogId=magnking&logNo=221285120060&proxyReferer=https%3A%2F%2Fwww.google.com%2F

ubuntu version: 16.04 LTS

root 권한으로 패키지 버전 업데이트하기
sudo apt-gat update
nginX 인스톨 하기
sudo apt-get install nginX
Y to continue
ubuntu firewall 확인
sudo ufw status
Status: inactive

ubuntu firewll 활성화 하기
sudo ufw enable
y를 눌러서 활성화
방화벽에서 nginX로 접근 허용하기
sudo ufw allow 'Nginx HTTP'  
HTTPS 등도 있음
sudo ufw allow ssh
서버 외부에서 접근하지 못하게 되지 않도록 ssh 도 접근 허용

ubuntu firewall 재확인
sudo ufw status

Status: active
...
ubuntu system control(systemctl)로 nginX 동작 확인하기
systemctl status nginx
....
Active: active(running)....
....

systemctl로 할 수 있는 것들
systemctl stop nginx
systemctl start nginx
systemctl restart nginx
configure 파일 설정하기
sudo vi /etc/nginx/sites-available/items-rest.conf
페이지 작성

i를 눌러 insert 모드로 들어가기
server {
 listen 80;
 real_ip_header X-Forwarded-For;
 set_real_ip_from 127.0.0.1;
 server_name localhost;


 location / {
  include uwsgi_params;
  uwsgi_pass unix:/var/www/html/items-rest/socket.sock;
  uwsgi_modifier1 30;
 }


 error_page 404 /404.html;
 location = /404.html {
  root /usr/share/nginx/html;
 }


 error_page 500 502 503 504 /50x.html;
 location = /50x.html{
  root /usr/share/nginx/html;
 }

}
esc를 누르고

:wq
를 입력(저장후 종료)

작성한 파일 enable 하기
sudo ln -s /etc/nginx/sites-available/items-rest.conf /etc/nginx/sites-enabled/
socket 파일에 접근하기
sudo mkdir /var/www/html/items-rest
root 권한으로 만든 디렉토리에 소유자(owner) 바꾸어 주기
sudoo chown jim:jim /var/www/html/items-rest

디렉토리로 이동
cd /var/www/html/items-rest/
github의 project clone 하기
git clone https://github.com/your-repository-address . 
공백과 . 의 의미는 모든 내용을 여기로 복제하라는 의미입니다.

로그 디렉토리 만들기
특정 앱에서 필요한 폴더를 만들어주는 과정이라서 앱에 따라서 달라지는 부분입니다.
mkdir log
python 패키지 매니저 설치하기
sudo apt-get install python-pip python3-dev libpq-dev
virtual environment 인스톨 하기
pip install virtualenv
virtualenv venv --python=python3.5
virtual environment 활성화 하기
source venv/bin/activate
requirements.txt의 필요 패키지들 설치하기
pip install -r requirements.txt
service 파일 만들기
sudo vi /etc/systemd/systemd/system/uwsgi_items_rest.service
i 를 입력해서 insert 모드에 들어가기
[Unit]
Description=uWSGI items rest

[Service]
Environment=DATAVASE_URL=postgres://jim:1234@localhost:5432/jim   //유저:패스워드@localhost:port/database
ExecStart=/var/www/html/items-rest/venv/bin/uwsgi --master --emperor /var/html/items-rest/uwsgi.ini --die-on-term --uid jim --gid jim --logto /var/www/html/items-rest/log/emperor.log
Restart=always
KillSignal=SIGQUIT
Type=notify
NotifyAccess=all

[Install]
WantedBy=multi-user.target
esc 
:wq
uwsgi 파일 변경하기
vi uwsgi.ini
모든 내용 삭제하기
d  -> shift + g 
[uwsgi]
base = /var/www/html/items-rest
app = run
module = %(app)

home = %(vase)/venv
pythonpath = %(base)

socket = %(base)/socket.sock

chmod-socket = 777

processes = 8

threads = 8
  
harakiri = 15

callable = app

logto = /var/www/html/items-rest/log/%n.log
esc
:wq

Flask app start 하기
sudo systemctl start uwsgi_items_rest
로그 확인하기
vi log/uwsgi.log
nginx의 default configuration property 삭제하기
sudo rm /etc/nginx/sites-enabled/default 
nginx reload 하기
sudo systemctl reload nginx
nignx restart 하기
sudo systemctl restart nginx
app start 하기
sudo systemctl start uwsgi_items_rest