Using: AWS (Amazon Web Services, EC2) Elastic Beanstalk
* pip freeze
   -- This command lists all of the packages installed in your virtual environment
   -- output from pip freeze to requirements.txt.
      -- this file tells Elastic Beanstalk to install the libraries during deployment

* deploy with EB CLI
* initialize our EB CLI repository
* create an environment and deploy our website

Cleanup
* terminate our Elastic Beanstalk environment
   -- eb terminate flask-env

*We will be deploying after every major change that is made, possible every 2 weeks. This may change depending on the circumstances. 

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
