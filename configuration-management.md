
# THIS IS A DRAFT!

# Configuration Management

## Linux

  * legacy puppet 3 for legacy systems

  * ansible/packer stored in git for ami creation in AWS

  * default base ami should be recent [Amazon Linux 2](https://aws.amazon.com/amazon-linux-2/)
    * how to find latest Amazon Linux 2 image? here's the latest image on
      190131:

      ```
      aws ec2 describe-images --image-id `aws ec2 describe-images --owners amazon --filters 'Name=name,Values=amzn2-ami-hvm-????.??.?.????????-x86_64-gp2' 'Name=state,Values=available' --output json | jq -r '.Images | sort_by(.CreationDate) | last(.[]).ImageId'` | jq .
      {
        "Images": [
          {
            "Architecture": "x86_64",
            "CreationDate": "2018-05-10T00:12:50.000Z",
            "ImageId": "ami-31394949",
            "ImageLocation": "amazon/amzn2-ami-hvm-2017.12.0.20180509-x86_64-gp2",
            "ImageType": "machine",
            "Public": true,
            "OwnerId": "137112412989",
            "State": "available",
            "BlockDeviceMappings": [
              {
                "DeviceName": "/dev/xvda",
                "Ebs": {
                  "DeleteOnTermination": true,
                  "SnapshotId": "snap-0a7f0e935169ed8c9",
                  "VolumeSize": 8,
                  "VolumeType": "gp2",
                  "Encrypted": false
                }
              }
            ],
            "Description": "Amazon Linux 2 LTS Candidate AMI 2017.12.0.20180509 x86_64 HVM GP2",
            "EnaSupport": true,
            "Hypervisor": "xen",
            "ImageOwnerAlias": "amazon",
            "Name": "amzn2-ami-hvm-2017.12.0.20180509-x86_64-gp2",
            "RootDeviceName": "/dev/xvda",
            "RootDeviceType": "ebs",
            "SriovNetSupport": "simple",
            "VirtualizationType": "hvm"
          }
        ]
      }
      ```

  * Use [AWS systems manager](https://docs.aws.amazon.com/systems-manager/latest/userguide/what-is-systems-manager.html)

## Windows

  * puppet for legacy systems

## AWS

  * Record configuration state with [AWS config service](https://docs.aws.amazon.com/config/latest/developerguide/WhatIsConfig.html)

  * Deploy infrastructure as code using [AWS cloud formation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html)

  * store code and parameters that creates cloudformation in git

