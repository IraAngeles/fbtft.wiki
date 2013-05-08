Setting up Samba on the rPi makes it easy to do development on it from Windows.

Guest access is enabled, and given _root_ priviliges.

This is a perfect example of **no security at all** configuration.  


## Install

    apt-get -y install samba

## Configure
Add configuration options. [global] at the top and shares at the bottom of the file.

/etc/samba/smb.conf

    [global]
       guest account = root
       disable netbios = yes

    [usrsrc]
       read only = no
       path = /usr/src
       guest ok = yes
       browseable = yes
       map archive = no
       create mask = 0644

    [roothome]
       read only = no
       path = /root
       guest ok = yes
       browseable = yes
       map archive = no
       create mask = 0644

## Apply

    service samba restart

![piwik](https://tronnes-org.secure.domeneshop.no/piwik/piwik.php?idsite=5&rec=1&action_name=Setup_Samba)