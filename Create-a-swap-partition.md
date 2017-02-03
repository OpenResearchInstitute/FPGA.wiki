
# References

[[http://askubuntu.com/a/33703 ]]

# Steps

* Install gparted with "sudo apt-get install gparted"

* Run gparted. Select the SSD (/dev/sda in my case)

* Write a new GPT partition table

* Create a partition, with a size of 4096MB of type linux-swap. I admit a 4GB swap on an SSD is massive overkill.

* Write the changes. Note the swap device (/dev/sda1 in my case)

* Execute "sudo mkswap /dev/sda1". Make a note of the UUID

* Execute "sudo swapon -U <UUID>"

* Add "UUID=<UUID>    none    swap    sw      0   0" to the end of /etc/fstab

* Reboot and run "top" to confirm the swap was created

* Modify /etc/sysctl.conf to set swappiness value to 50. See [[http://askubuntu.com/questions/259739/kswapd0-is-taking-a-lot-of-cpu]]

* Reboot so the change takes affect.