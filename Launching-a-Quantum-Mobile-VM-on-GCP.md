**WARNING** This information is deprecated and has been moved to:https://quantum-mobile.readthedocs.io/

## Prerequisites

 * An account on [cloud.google.com](cloud.google.com)
 * A project with Compute Engine API enabled (see their [quickstart docs](https://cloud.google.com/compute/docs/quickstart-linux) )


## Launching the VM

 * Go to [https://console.cloud.google.com/compute/imagesDetail/projects/marvel-nccr/global/images/quantum-mobile-20-05-0](https://console.cloud.google.com/compute/imagesDetail/projects/marvel-nccr/global/images/quantum-mobile-20-05-0)  
 * Click on "CREATE INSTANCE"
 * Adapt VM to your needs
 * Use `ssh-keygen` on your machine to create an SSH private-public key pair
 * Open the public key in a text editor & edit the `user@server` bit at the end, replacing `user` by `max` 
 * Under "Security", copy-paste the public SSH key  
   (GCP will add this key to the `max` user)
 * Click on "Create"
 * Copy IP address

After a few seconds, you should be able to log in to your new server via
```
ssh max@<IP> -i /path/to/private_key
```