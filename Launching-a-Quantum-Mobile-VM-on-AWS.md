**WARNING** This information is deprecated and has been moved to:https://quantum-mobile.readthedocs.io/

### Instructions
 * Open the Amazon EC2 console at https://console.aws.amazon.com/ec2/.
 * Click "Launch instance"
 * Select "Community AMIs"
 * Enter AMI ID in search bar (without `ami-` prefix, e.g.: `006638a0a99849fc3`)
 * Select Quantum Mobile AMI
 * Select instance type depending on your computational needs (e.g. `t2.medium`)
 * (optional) click through to storage section if you need to change the disk size from the default of 15GB
 * Click "Review and Launch" 
 * Click "Launch"
 * Create a new key pair
 * Launch the VM

### Note
Since Quantum Mobile is based on the Ubuntu image, the SSH public key will be added to the `ubuntu` user (hardcoded by AWS), while the simulation environment has been set up for the `max` user.  
In order to log in as the `max` user using your key, do the following:

```
ssh ubuntu@<IP> -i /path/to/key.pem
sudo cat ~ubuntu/.ssh/authorized_keys  >> ~max/.ssh/authorized_keys
exit
```
Now you can log in as the `max` user:
```
ssh max@<IP> -i /path/to/key.pem
```