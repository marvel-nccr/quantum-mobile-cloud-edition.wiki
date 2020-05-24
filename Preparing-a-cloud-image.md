## General things to consider

 * Choose Ubuntu 18.04 LTS image
 * Start with a disk that is large enough to build the image - e.g. 15GB
   * On GCP, a 10GB image was not large enough to build QM 20.3.1 (it worked after removing temporary files)
   * After cleaning, QM 20.3.1 occupied 6.1GB disk space on GCP; i.e. a default size of 15GB is probably also fine for new users (but GCP allows to change the disk size when creating a VM from the image)
 * Choose at least 2 CPUs with 4GB of RAM
   * Your configuration may also be the standard configuration shown to users creating a VM using your image (to figure out?)
   * You won't need it for long, so price for CPU/RAM is of no concern
 * Metadata:
   * name: `quantum-mobile-20-05-0`  (GCP only allows alphanumeric characters + dashes)
   * family: `quantum-mobile`
   * description: 

          Quantum Mobile Workhorse Server v20.05.0
          See https://github.com/marvel-nccr/ansible-playbook-workhorse

## AWS peculiarities

 * Create new keypair from the GUI - note: will always be added to `ubuntu` user
 * List image publicly: After creation, edit the properties and select "public"


## GCP peculiarities

 * GCP lets you create the SSH keypair by yourself:
   * Create new SSH keypair on your machine. 
   * Edit the `user@server` bit at the end of the public key to user "ubuntu" (GCP detects this user and adds the SSH public key for this user in the VM)
   * add public key to VM
 * VM IP seems to be stable even between stop/start of VM
 * Creating the image
   * GCP distinguishes between "Machine images" (private) and "Images" (can be public). You want the second option.
 * List image publicly: (not sure whether there is a way to do this via the GUI)
   * Click on "cloud shell" logo on the top right
   * Paste command

          gcloud compute images add-iam-policy-binding quantum-mobile-20-05-0 \
              --member='allAuthenticatedUsers' \
              --role='roles/compute.imageUser'


## Pricing

   * Image pricing (for us to host it):
     * magnetic: 8.5c/GB/month (GCP)
   * Disk pricing (for users): 
     * magnetic: 4c/GB/month (GCP), 2.5c/GB/month (AWS)
     * SSD: 10c/GB/month (AWS)

