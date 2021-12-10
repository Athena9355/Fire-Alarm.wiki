# Deployment: Steps
Using: AWS (Amazon Web Services, EC2)
## Launch your instance (from AWS EC2)
* Launch instance using Ubuntu Server 20.04 LTS SSD Volume Type (Type 2)
* Create new security group
1. Type 1: SSH (default settings)
2. Type 2: HTTP (default settings)
3. Type 3: HTTPS (default settings)
* To launch: Make new key pair. Key pair (RSA) for team Fire Alarm: siyakeypair
* Connect to instance through SSH Client
## Through Terminal: 
Set up environment:
4. ~ $ sudo apt update; sudo apt upgrade
5. ~ $ sudo apt install python3-pip nginx
6. ~ $ sudo pip3 install virtualenv
7. cd ~
Replace flask-idea-homesite with your repo name
8. virtualenv -p /usr/bin/python3 homesite
9. source homesite/bin/activate
Requirments.txt
10. pip install gunicorn
11. pip install -r requirements.txt
Gunicorn Configuration File: 
12. sudo nano /etc/systemd/system/homesite.service
    1. [Unit]
Description=Gunicorn instance to serve homesite web project
After=network.target

[Service]
User=pi
Group=www-data
WorkingDirectory=/home/pi/flask-idea-homesite
Environment="PATH=/home/pi/flask-idea-homesite/homesite/bin"
ExecStart=/home/pi/flask-idea-homesite/homesite/bin/gunicorn --workers 3 --bind unix:homesite.sock -m 007 main:app

[Install]
WantedBy=multi-user.target
13. Nginx Configuration File 
    1. server {
    listen 80;
    listen [::]:80;
    server_name idea.nighthawkcodingsociety.com;

    location / {
        include proxy_params;
        proxy_pass http://unix:/home/pi/flask-idea-homesite/homesite.sock;
    }
}
Validate Gunicorn Configuration File 
14. sudo systemctl start homesite.service
15. sudo systemctl enable homesite.service
16. sudo systemctl status homesite.service
Validate Nginx Configuration File 
17. sudo ln -s /etc/nginx/sites-available/homesite /etc/nginx/sites-enabled
18. sudo nginx -t
19. sudo systemctl restart nginx
20. sudo systemctl status nginx
## freenom.com to register public IP address for domain
.tk
Test! 


# Deployment Update
1.  From terminal: ssh -i siyakeypair.pem ubuntu@52.53.159.205
2. ubuntu@ip-172-31-4-121:~$ cd Fire-Alarm/
ubuntu@ip-172-31-4-121:~/Fire-Alarm$ 
3. git pull: ubuntu@ip-172-31-4-121:~/Fire-Alarm$ git pull
4. ubuntu@ip-172-31-4-121:~/Fire-Alarm$ source homesite/bin/activate
(homesite) ubuntu@ip-172-31-4-121:~/Fire-Alarm$
5. (homesite) ubuntu@ip-172-31-4-121:~/Fire-Alarm$ pip install -r requirements.txt
...
6. (homesite) ubuntu@ip-172-31-4-121:~/Fire-Alarm$ sudo systemctl restart homesite.service 
(homesite) ubuntu@ip-172-31-4-121:~/Fire-Alarm$  
