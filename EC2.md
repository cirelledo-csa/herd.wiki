Running naked ec2?! Don't do it! Look at services like lambda/fargate/rds/load balancers + launch configuration/etc
but if you must then use our std ec2 delivery method which is currently very much still in development:

howto build ec2 images with packer/ansible: https://doc.devops.ucop.edu/salami/index.html

howto deploy ec2 instances in aws:

Login to cloud9

git clone https://git-codecommit.us-west-2.amazonaws.com/v1/repos/amigo

cd amigo
source venv-python3/bin/activate
cd aws

Look at the Readme.txt