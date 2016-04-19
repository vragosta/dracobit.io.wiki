## Connecting via SSH

1. Create a directory in a place of your choosing.
2. Obtain keyfile from aws console.
3. Add keyfile to the newly created directory.
4. Change the permission of the keyfile from inside the directory.  
    `chmod 400 vragostakey.pem`
5. SSH into the server with keyfile as parameter.
    `ssh -i "vragostakey.pem" vragosta@ec2-52-27-14-187.us-west-2.compute.amazonaws.com`

## Connecting via the AWS Console

1. Go to this url `https://352729583967.signin.aws.amazon.com/console` and login with your aws credentials.

## Connecting via FileZilla

1. Open Site Manager.
2. Create a **New Site** with the following credentials:
 * Hostname: ec2-52-27-14-187.us-west-2.compute.amazonaws.com
 * Protocol: SFTP - SSH File Transfer Protocol
 * Logon Type: Normal
 * Username: SSH Username ( Inquire within )
 * Password: None
3. Add the keyfile to the configuration:
 * Click **FileZilla->Settings**
 * Under **Connection** Click **SFTP**
 * Click **Add Keyfile** and select the appropriate keyfile.