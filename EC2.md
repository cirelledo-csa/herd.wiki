Running naked ec2?! Don't do it! Look at services like lambda/fargate/rds/load balancers + launch configuration/etc
but if you must then use our std ec2 delivery method:

Login to cloud9

git clone https://git-codecommit.us-west-2.amazonaws.com/v1/repos/amigo

cd amigo
source venv-python3/bin/activate
cd aws

Look at the Readme.txt