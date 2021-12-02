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
