Overview
FTP blows and you want to simply git push hostgator master out to your desired directory. It's pretty easy.

Assumptions
You've gotten Hostgator to authorize you to use SSH
The server has git
You know that Hostgator uses port 2222 for SSH(On shared Hosting Package.)
You have enabled and activated SSH access from cpanel.(This enables a passwordless access)

Step 1: Put your public key on the server
Go ahead and SSH into the box: [See hostgator's step by step approach to set ssh up from cpanel.](https://www.hostgator.com/help/article/how-do-i-get-and-use-ssh-access#connect)

ssh USER_NAME@your-domain.com -p 2222
...
Enter your password: *****

Copy your public key from your machine. It's typically found in ~/.ssh/id_rsa.pub. 
Open that file in Sublime (or something) and copy it. Then, on the Hostgator server, paste it in the following file: ~/.ssh/authorized_keys.
It's possible that the authorize_keys file may not exist. If that's the case just touch authorized_keys in that directory to create it.
To copy it easily, use the following command in the exact directory where the ssh was generated.

To copy the ssh on Mac, use: pbcopy < ~/.ssh/id_rsa.pub
To copy the ssh on Windows PC, use: clip < ~/.ssh/id_rsa.pub
This would copy all the ssh code then navigated to your host ssh space and do ctrl + v or command v.(paste)


Step 2: Initialize a repo and configure it
It is good practice to initialize a repo outside your public_html or www folder.
cd into your directory. An example might be /repo/your-domain.com.git. Initialize the repo with:

git init --bare(This would make sure that the repo is created without any files in it, an empty repo)
`whatever@whatever.com [~]# cd whatever.git`
`whatever@whatever.com [~/whatever.git]# cd hooks`
Navigate into the folder, then we need a post-receive hook in the hooks folder which we would create ourselves.
PATH-TO-REPO/whatever.git/hooks# "vi post-receive" <== Enter without the quote.
While in vi mode(Sometimes referred to as multiline comment or bash mode.)
Enter the following:
`#!/bin/sh`
`git --work-tree=/FULLPATH-TO-WEBSITE --git-dir=/FULLPATH-TO-REPO checkout -f`

(Save and return using esc 2x, then type :wq!) On a mac. It might be shift + z on your windows pc.
the, type `chmod +x post-recieve`

`whatever@whatever.com [~/whatever.git/hooks]# chmod +x post-receive`
`whatever@whatever.com [~/whatever.git/hooks]# exit`
`logout`
`Connection to whatever.com closed.`


Host hostgator
    User USER_NAME
    HostName YOUR_DOMAIN
    Port 2222
    PreferredAuthentications publickey
Now, you can simply ssh hostgator and get a connection.

Step 4: Setup Hostgator as a git remote
On your local machine, navigate to your repo and run the following command:

git remote add hostgator ssh://user-name@your-domain.com:2222/full/path/public_html/your-domain.com
I had to add the full path to get everything to work properly. You can find the full path in your control panel.

Step 5: git push
Now you can simply:

git push hostgator master
Done.


NOTE:::

To delete a .git,: 

rm -rf .git