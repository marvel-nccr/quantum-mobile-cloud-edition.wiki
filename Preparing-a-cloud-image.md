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

          Quantum Mobile Cloud Edition Server v20.05.0
          See https://github.com/marvel-nccr/quantum-mobile-cloud-edition
