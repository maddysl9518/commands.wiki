------------change permission root to ec2-user--------------

sudo chown ec2-user:ec2-usr -R /opt


---------------------copy-------------------

PS C:\Users\mlokhand\Desktop\keys\newkey> scp -p -i C:\Users\mlokhand\Desktop\keys\newkey\devops.pem C:\Users\mlokhand\Desktop\keys\keyser.pem ec2-user@3.83.86.33:/opt
keyser.pem                                                                                                                                                 100% 1678     4.3KB/s   00:00
PS C:\Users\mlokhand\Desktop\keys\newkey>