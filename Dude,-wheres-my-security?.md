# Dude, where's my security?

### Introduction:


Under this tutorial, I will assume that you have a decent understanding of a few principles.
- First being that you understand how Networking works, what a tongue twister. Shocking topic I'm sure, but only low voltage.
- That you understand how to configure a VPN(virtual private network) on your own system.
- And lastly, that you have either Windows(most current version) or a Flavor of Linux installed, and have admin/root access to that system.

Now that, that is out of the way! Let us begin!

#### But whats a start menu?
Before any of this, enlist the services of a VPN (Virtual private network) of your choosing. And use it at all times before you connect to the server, **DO NOT EVEN CONSIDER CONNECTING WITHOUT A VPN ACTIVE**. Security first, and always. We need to focus on being layered, like an onion, or an Ogre.


So, to begin, we will fire up an SSH(secured shell) client to connect to our remote server or servers, and configure it properly. See the images below.

![Figure 1](https://github.com/oldkingcone/Tutorials/blob/master/Putty_Client.PNG)


The very first thing we are going to do, is generate a Key to be used for all SSH connections, by using this:

![Figure 2](https://github.com/oldkingcone/Tutorials/blob/master/Putty_Keygen.PNG)

Here what you will want to do, is generate a key with a bit size greater than 2048(the reason for this, is the larger the keysize the more difficult it will be to crack.) I personally choose key bit sizes in excess of 8,000 bits in size, but I am paranoid about security on the web.

![Steps to generate a strong key](https://github.com/oldkingcone/Tutorials/blob/master/Putty_Keygen.PNG)

There are supposed to be 2 arrows on that image. One pointing to the Key Size text area, and a second one pointing to the Generate Key button, you need to specify a larger key size before hitting generate key, otherwise you will be stuck with a 2048 bit key, which has been proven to not be that strong.

Once you hit the Generate Key button, you will be prompted to move your mouse around the boxed area for a few seconds to help with a thing called Entropy(which is randomness used from various methods to include keyclicks, moving the pointer around the screen, and even which keys you press.) The end result will resemble something similar to this.

![Generated key](https://github.com/oldkingcone/Tutorials/blob/master/Generated_Key.PNG)

The key things(heh, little puns) that I NEED to point out, are pointed to with red arrows. They are the key comment, which is text added at the end of the key to ensure its uniqueness, the Key passphrase, which should be obvious for obvious reasons... But if you do not select a key passphrase the key is stored in plain text, which means anyone can  use the key if they have it, so set one. The last thing is saving the keys, just because they are generated does not mean they are stored anywhere in your system outside of volatile memory, or RAM. So choose a place that is safe for the keys to reside, preferably in an encrypted volume within your system. More layers means less chances of them being stolen. You will need to save both the public key and the private key, they are a pair, a couple, and it would be rude to split them up. **EXPORT AS SSHv2 KEY USING THE CONVERSION DROP DOWN MENU**. FreeBSD SSH, which is the client/server software used with **ALL** ssh connections, will not recognize PuTTY keys, because they are not used anywhere else other than Windows and PuTTY. 

Also, remember where the exported key is, this is the key that will be uploaded to the server(VPS) to be used on the server for verification of **YOU**. Make sure when you copy it to the server, that it is stored inside your home directory under the `.ssh` folder, inside the `authorized_keys` file. This is the file that the SSH server will look for to ensure that the keys match.

After the keys have been generated, now is the time to use them! There is a nice little tool on Linux called ssh-copy-id that can be used to copy the keys over to a server for use. But since we are using PuTTY, we have chosen a difficult route. Which will be done with WinSCP, that is a tutorial for another day, but the main thing behind it is being able to access the remote server with password access and uploading the key for it. Once the key is uploaded, **ENSURE THAT** you have shut off password authentication within a file located at `/etc/ssh/sshd_config` a tutorial covering such a topic can be found here: [SSHD Config for keyed only access](https://www.ssh.com/ssh/sshd_config/) as I will not be covering it.

---
##### Linux systems:

This can be done on Linux by using the following commands:

> `ssh-keygen -b 9548`

The above command should explain itself, but if it does not. the `ssh-keygen` command tells the ssh subsystem(either OpenSSH or OpenSSL to generate a key file). The `-b` flag specifies a key strength to be used in `bits`, the higher the number the stronger the key.

> `ssh-copy-id [-i [identity_file]] [user@]machine`

The above command is pretty basic, it is telling the system to SSH into the remote host(using a password to authenticate), and copy the RSA key onto the server, placing it inside of `~/.ssh/authorized_keys`. This is the most simple way to copy an ID over to a server.

Once this is complete, edit your ssh_config(on your local system) file located in: `/etc/ssh/ssh_config` and append this above this line `Host *`:

- `cd /etc/ssh/; ls | grep ssh_*`

The above command is actually 3, `cd` or change directory into `/etc/ssh/`, then list contents of the directory `ls` putting the output of the list contents command into `grep` a handy search command that can search with regular expressions, searching for `ssh_*` anything with ssh and underscore at the beginning of the file name.

```config
Host yourvpsserverip
     HostName someserver.somehost.com # or you can just use a username@ip setup.
     User billyjoe_confused
     Port 4242 # or comment this portion out for default ssh port.
     IdentityFile ~/.ssh/id_rsa # THIS IS THE KEYFILE LOCATED AT ~/.ssh/
```

The reason for placing this inside that file, is with most Linux config files, the first match is the winner, now that works in a double edged sword fashion. That means it will iterate through the list trying every thing(if set up wrong) and accidentally sharing your keys with the world! So, set this up carefully.

Finally, to test that it is working properly.

- `ssh yourusername@yourserverIP -vv`

The `-vv` switch, tells ssh to display debug information to the terminal, so you can diagnose what is happening and when.

Ta'da you have set up your *nix system to use keys with the proper host! 


---
The next thing to do will be to load the keys into memory for use when using SSH, on windows there is a nifty program for this called Pageant the images below show an example of a properly loaded key:

![PGNT load key](https://github.com/oldkingcone/Tutorials/blob/master/Pagent_setup.PNG)

You will need to navigate to the directory you choose to house your keys:

![Key directory](https://github.com/oldkingcone/Tutorials/blob/master/loading_key.PNG)

Once you have entered a passphrase, if you selected on, this is what Pageant will look like with a properly loaded key.

![Loaded key Hooray!](https://github.com/oldkingcone/Tutorials/blob/master/loaded_key.PNG)

#### Now what?!

Now for the fun part!! Say you want to fully pad yourself, and hide what you are doing online? This is the fun part, configuring a Linux based system as your personal sandbox. This part will go very quickly, so try to follow along. 

Step 1:
Assuming you followed the SSHD Config tutorial linked above, here are a few tips and tricks to use to further obfuscate yourself. You will need to navigate to the `etc` folder on the server, by using:
- `cd /etc/`

Then edit your `resolv.conf` file inside that directory. Using this command: 

`sudo nano /etc/resolv.conf`

Next you will need to enter this exactly as seen:
```
   search local
   nameserver 1.1.1.1
   nameserver 1.0.0.1
```

Added security tip!
> `sudo chattr +i /etc/resolv.conf`

Try to guess what the above command does! Give up? It sets an immutable flag on the file, so that it cannot be altered in anyway by the system, or, the root user.

The importance of this you may ask? Well those nameservers are Cloud Flares own public encrypted DNS servers. Which means further anonymity while using this method. This will cloak your DNS requests, to a degree.

The next and more key part is to run these commands:

> sudo apt install torsocks tor lynx

The first two options should be painfully obvious, the 3rd, I will cover later.

To force everything through Tor at all times, use this program:
[TorGhost](https://github.com/susmithHCK/torghost)

With that installed and running, you should, be able to push all traffic through the Tor network. You can chain this to as many servers as you want but keep in mind two things, first being there will be a slow response time in requests made out, and that it will get expensive. With the vpn + the ssh key + tor, it will be incredibly difficult to not only track but, sniff the traffic. With this you are basically creating your own personal node that you **KNOW** no one is sniffing.

For added security you can also add a VPN to the server on top of this configuration, which means, that you will be even more cloaked. Just make sure that under `/etc/ssh/sshd_config` you edit this line `ListeningAddress 0.0.0.0` to your servers public IPv4 Address, so that way you will not lose connection once the VPN or Tor starts.

Once all of these steps are complete, you are ready to start surfing the web from your server! I know you're thinking... "Bro, but how the eff am I supposed to do that with **NO BROWSER**".

This is where Lynx comes in, Lynx is a text based browser, there are no pretty images, or graphics and you will use the arrow keys to navigate around the website, it is lightweight, and not so easily exploited as things like, Internet Explorer, Firefox, or Chrome is, and it will not report your web browsing habbits to Google, Apple, or anywhere else. Enjoy true anonymity online my friends.

To use Lynx, run this:

- `torsocks lynx doileak.com`


----
#### Ogres are like onions, and so shall my server be:

Added point of security, these scripts:

```bash
# save this file as my_security
#!/bin/bash
$tou= $(touch ~/curious_ip; chmod +600 ~/curious_ip)
$touc= $(touch ~/white_list; chmod +600 ~/white_list)
$scan= $(bash ~/ip_filter)
echo "Creating curious_ip file in home directory!"
$tou
echo "Done"
echo "Creating whitelist file!"
$touc
echo "Done"
echo "Calling ip_filter script!"
$scan 
```


```bash
# save this file as ip_filter
#!/bin/bash
echo "Starting logfile scan"
for item in $(find /var/log/* -name '*.gz' | grep "*fail*"); do
	echo "Found compressed log file: " $item
	echo "Found type: " $(file $item)
	zcat $item | cut -f1 -d' ' | uniq >> ~/curious_ip
done

for item in $(find /var/log/* -name '*.log' -o -name '*.log.1' | grep "*fail*"); do
	echo "Found regular log files: " $item
	echo "Type: " $(file $item)
	cat $item | cut -f1 -d' ' | uniq >> ~/curious_ip
done

for item in $(cat ~/curious_ip); do
	echo "IP: " $item
	iptables -A INPUT -s $item -j DROP>> ~/.ahole/blacklisted_ipaddresses
done
```

Will search through logs and extract out IP addresses, from Apache Auth Logs. This can be modified just a bit to search within authfail logs, the faillog, or anything else. That I will leave to you to figure out how to do, I edited the last line with useful stuffs, to include the iptables command to forcibly drop all connections from an offending IP.

To have that file run on a Linux system, in your home directory(`cd ~`) save it as this: `ip_filter`. Then execute this command on the file: `chmod +x ~/ip_filter` to make it executable.

To have this script run every so often, say maybe 1 time every 6 hours and 13 minutes, you will need to edit your crontab file, scary... I know. 
```
*     *     *   *    *        command to be executed
-     -     -   -    -
|     |     |   |    |
|     |     |   |    +----- day of week (0 - 6) (Sunday=0)
|     |     |   +------- month (1 - 12)
|     |     +--------- day of        month (1 - 31)
|     +----------- hour (0 - 23)
+------------- min (0 - 59)
```

Read this, and make sense of it, this is how cron determines time intervals. To have it execute this command with root privileges, simply append this line to the crontab file:
```
13     6     *     *     *    root     bash ~/ip_filter
``` 
---
#### Bonus level!
```bash
# save this file as my_lockdown
#!/bin/bash
for item in $(find /etc/* -name '*.conf'); do
       echo "Selecting $($item) for immutable flags!"
       chattr +i +a $item >> ~/.security_setup/locked_files
done
echo "Finished"
$passwd_lock= $(chattr +i /etc/passwd)
echo "Locking down the passwd file $($passwd_lock)"
$passwd_lock
echo "Done"
```

This part is important. This will lock your system down from any and all unauthorized modifications. Because every file will be immutable, in other words, it cannot be changed at least not by the root user or the system. Be very aware this will cause some installs to fail, as some programs rely on a non-privileged user to exist, so the programs can run under a non 0 UID. If some installs fail, run this command `chattr -i` and the full directory where the file exists, Example would be:
 - `chattr -i /etc/passwd`




#### Conclusion!

I hope you enjoyed this as much as I enjoyed writing it. Please feel free to share this as far as possible, and as always, give the crew of Freedom45 a shout please! I hope after reading this, you as a user will take the topic of security a bit differently. With this guide in hand, we as the users can take the power these major companies have over our data, and who we are, back. 