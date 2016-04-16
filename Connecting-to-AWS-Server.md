## Connecting via SSH

1. Create a directory in a place of your choosing.
2. Obtain keyfile from aws console.
3. Add keyfile to the newly created directory.
4. Change the permission of the keyfile from inside the directory.  
    `chmod 400 vragostakey.pem`
5. SSH into the server.  
    `ssh -i "vragostakey.pem" vragosta@ec2-52-27-14-187.us-west-2.compute.amazonaws.com`

## Connecting via the AWS Console

1. Go to this url `https://352729583967.signin.aws.amazon.com/console` and login with your aws credentials.