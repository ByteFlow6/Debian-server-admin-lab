I started by creating the groups. I used the following commands:
```
sudo groupadd systemadmins
sudo groupadd developers
sudo groupadd security
sudo groupadd management
sudo groupadd analyst
```

Next, I checked the IDs of the created groups with the command:
getent group systemadmins developers security management analyst

After that, I created the users themselves:
```
sudo useradd -m -g systemadmins admin01
sudo useradd -m -g developers dev01
sudo useradd -m -g developers dev02
sudo useradd -m -g security sec01
sudo useradd -m -g security sec02
sudo useradd -m -g management manager01
sudo useradd -m -g analyst analyst01
```

Here I used the -m flag to create individual directories that will serve as a workspace for each user where they can store the results of their work.
I also added one of the users to a secondary group in addition to their primary one, just to test this option as well:
sudo usermod -aG security dev01

Then I checked each user and group using the commands id admin01 and getent group systemadmins. Even though I already knew who was where since I had just created them, I think it is a good practice for the future to verify whether users are configured properly in the system.
