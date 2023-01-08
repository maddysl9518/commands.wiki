----------------------copy file local to ec2 ----------------------------------

PS C:\Users\mlokhand\Desktop\keys\newkey> scp -i ./devops.pem -r ./demo/* ec2-user@3.83.86.33:/opt
test.txt                                                                              100%    4     0.0KB/s   00:00
PS C:\Users\mlokhand\Desktop\keys\newkey>

-----------------------login----------------------------------------------------------------------------------
PC:\Users\mlokhand\Desktop\keys\newkey> ssh -i C:\Users\mlokhand\Desktop\keys\newkey\devops.pem ec2-user@3.83.86.33