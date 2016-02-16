I haven't gotten around to making an installation helper, so you'll need to manually edit the scripts to adapt them for:

 -- your email addresses

 -- your home directory names.  I have left it as "/home/homeowner", and this occurs MANY places in most or all the scripts.

 -- your iptables rules.  I have suggested some that assume your internet side interface is names "eth0", and that you have no other interface, although I might have overlooked a reference in them to my eth1 interface.

Also note that I've included a script ("remakebuildiptablesfromiptables") that will re-create the shell script buildiptables.sh from your functional iptables ruleset (you decide when you have a functional ruleset).  That shell script created by it is dynamically maintained by the other scripts when they modify iptables the ruleset.  When executed in the event that netfilter-persistent didn't do its job, buildiptables.sh will re-populate iptables for you by virtue of the crontab entry I listed in the crontab listing.  I have seen the need for this; that is why I wrote this script.  Note that I left remakebuildiptablesfromiptables with a limited vocabulary.  If you start making up iptables rules that utilize more loadable module options than I've programmed it for, you'll have to increase the ability of remakebuildiptablesfromiptables by adding lines of script to it.  If you would post those changes here for everyone else to benefit from, the world would be a better place and thank you.  If you so decide, make sure you don't just post without testing them because the iptables documentation is VERY fallible for loadable module options!

I am no expert on the persistence of iptables using netfilter-persistent, but just installing it will not be quite enough to have it function.  You will have to place references to it in a place or two.  googling for them will get you a lot of obsolete information, and you won't know what is current versus obsolete.  This much I can tell you:   The main file you'll need to make that will get netfilter-persistent to begin working is /etc/network/if-down.d/iptables-save.sh and is chmod 755 to execute.  What the file name is exactly doesn't really matter; adjust to suit your taste.  Just make sure it is located in that directory and it contains a shell instruction that saves your iptables ruleset after checking its validity.  I just have one line in it, not even a #!shell line: 

`if [ $(/sbin/iptables -wnL|grep -wc ESTABLISHED) -gt 0 ]; then /etc/init.d/netfilter-persistent save;fi`

Also,be sure your /etc/init.d/netfilter-persistent file exists and contains some scripting; the default, at least.  Lastly, see http://stackoverflow.com/questions/30818931/debian-8-iptables-persistent