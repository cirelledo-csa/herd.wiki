# THIS IS A DRAFT!
# EC2

Running naked ec2?! Don't do it! Look at services like lambda/fargate/rds/load balancers + launch configuration/etc
but if you must then use our std ec2 delivery method which is currently very much still in development:

# Default amis for AWS

  * default base ami should be recent [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/)
    * how to find latest Amazon Linux 2 image?

      ```
      aws ec2 describe-images --owners amazon --filters 'Name=name,Values=amzn2-ami-hvm-2.0.????????-x86_64-gp2' 'Name=state,Values=available' --output json | jq -r '.Images | sort_by(.CreationDate) | last(.[]).ImageId'
      ```

      This is the description of this ami on 190201:

      ```
      aws ec2 describe-images --image-id `aws ec2 describe-images --owners amazon --filters 'Name=name,Values=amzn2-ami-hvm-2.0.????????-x86_64-gp2' 'Name=state,Values=available' --output json | jq -r '.Images | sort_by(.CreationDate) | last(.[]).ImageId'` | jq .
      {
        "Images": [
          {
            "Architecture": "x86_64",
            "CreationDate": "2019-01-14T19:17:25.000Z",
            "ImageId": "ami-032509850cf9ee54e",
            "ImageLocation": "amazon/amzn2-ami-hvm-2.0.20190115-x86_64-gp2",
            "ImageType": "machine",
            "Public": true,
            "OwnerId": "137112412989",
            "State": "available",
            "BlockDeviceMappings": [
              {
                "DeviceName": "/dev/xvda",
                "Ebs": {
                  "DeleteOnTermination": true,
                  "SnapshotId": "snap-04359c6bb66cf4243",
                  "VolumeSize": 8,
                  "VolumeType": "gp2",
                  "Encrypted": false
                }
              }
            ],
            "Description": "Amazon Linux 2 AMI 2.0.20190115 x86_64 HVM gp2",
            "EnaSupport": true,
            "Hypervisor": "xen",
            "ImageOwnerAlias": "amazon",
            "Name": "amzn2-ami-hvm-2.0.20190115-x86_64-gp2",
            "RootDeviceName": "/dev/xvda",
            "RootDeviceType": "ebs",
            "SriovNetSupport": "simple",
            "VirtualizationType": "hvm"
          }
        ]
      }
      ```

## howto build ec2 images with packer/ansible: https://doc.devops.ucop.edu/salami/index.html

  * ansible/packer stored in git for ami creation in AWS

howto deploy ec2 instances in aws:

Login to cloud9

git clone https://git-codecommit.us-west-2.amazonaws.com/v1/repos/amigo

cd amigo
source venv-python3/bin/activate
cd aws

Look at the Readme.txt
