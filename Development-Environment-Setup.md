**Note**: Once you have an environment with the AWS CLI installed, supply the tool with your AWS credentials and preferences with the following command:

```
aws configure
```

### Option 1: Create an EC2 instance.
This creates a development environment on AWS EC2 that runs Ruby, Git among other necessary resources.

1. Login to [AWS Console](http://console.aws.amazon.com/). 
2. Create a [EC2 Key Pair](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/cfn-console-create-keypair.html), if you do not have one.
3. Go to [CloudFormation](https://console.aws.amazon.com/cloudformation/) and create a new stack with the ```create_dev_env.json``` file. (See [create_dev_env.json](https://raw.githubusercontent.com/stelligent/stelligent_commons/master/create_dev_env.json) ), providing the KeyPair name from step 2. _NOTE: You can find this file in your local git clone of the repository - in the root directory_.
4. Once complete, check the **Outputs** tab for the URL value. It will be the public IP address of your new instance.
5. Log in to your new instance with the following command:
```
ssh -i /path/to/keyname.pem ubuntu@<public-ip>
```

Alternatively, if you have AWS CLI installed locally, you can launch the stack with the following command:
```
aws cloudformation create-stack --stack-name <name_your_stack> --template-body "`curl https://raw.githubusercontent.com/stelligent/stelligent_commons/master/create_dev_env.json`" --region <region_with_your_key> --parameters ParameterKey=KeyName,ParameterValue=<your_key_name>
```
You can get the URL output once it is complete with the following command:
```
aws cloudformation describe-stacks --stack-name <name_of_your_stack>
```

### Option 2: Create a local vagrant box.

Follow the steps provided [here](https://github.com/stelligent/stelligent_commons/tree/master/local_dev_box).

Once you are logged into your vagrant box, you can install the AWS CLI with:
```
sudo apt-get install awscli
```

### Option 3: Use a pre-built Docker image

- Install Docker on host machine
- Configure git on host machine
- Set up ssh keys for git authentication in ~/.ssh/
- Run [this script](https://raw.githubusercontent.com/stelligent/devops_environment/master/start_environment.sh)

### Option 4: Install AWS CLI and Ruby locally.
**This option is not recommended.**

However, if you only need the AWS CLI: [Follow these instructions](http://docs.aws.amazon.com/cli/latest/userguide/cli-chap-getting-set-up.html).

If you need Ruby: [Follow these instructions](https://www.ruby-lang.org/en/documentation/installation/).