------------change permission root to ec2-user--------------

sudo chown ec2-user:ec2-usr -R /opt

--------------------aws configure & provide below inputs -------

PS C:\Users\mlokhand\Desktop\keys\newkey> aws configure
AWS Access Key ID [****************XKUG]:
AWS Secret Access Key [****************3xDA]:
Default region name [us-east-1]:



aws ec2 describe-instances

------------------ssh to ec2 machine-----------------

PS C:\Users\mlokhand> ssh -i C:\Users\mlokhand\Desktop\keys\newkey\devops.pem ec2-user@3.83.86.33
Last login: Sun Jan  8 16:09:38 2023 from ec2-18-206-107-28.compute-1.amazonaws.com

       __|  __|_  )
       _|  (     /   Amazon Linux 2 AMI
      ___|\___|___|

https://aws.amazon.com/amazon-linux-2/
[ec2-user@ip-172-31-95-144 ~]$ ls

---------------------copy dir local to ec2 machine-------------------

PS C:\Users\mlokhand\Desktop\keys\newkey> scp -i ./devops.pem -r ./demo/* ec2-user@3.83.86.33:/opt
test.txt                                                                              100%    4     0.0KB/s   00:00

---------------------copy file local to ec2 machine /opt------------------------------------------------

PS C:\Users\mlokhand\Desktop\keys\newkey> scp -p -i C:\Users\mlokhand\Desktop\keys\newkey\devops.pem C:\Users\mlokhand\Desktop\keys\keyser.pem ec2-user@3.83.86.33:/opt
keyser.pem                                                                                                                                                 100% 1678     4.3KB/s   00:00
PS C:\Users\mlokhand\Desktop\keys\newkey>

