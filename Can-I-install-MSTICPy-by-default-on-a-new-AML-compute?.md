We have created an AML compute install script and put it in the HowTo folder
on the Azure-Sentinel-Notebooks repo.
The script is here:
[aml-compute-setup.sh](https://github.com/Azure/Azure-Sentinel-Notebooks/master/HowTos/aml-compute-setup.sh)

1. Download the script to your local computer.
2. Add a new Compute instance

<img src="https://github.com/Azure/Azure-Sentinel-Notebooks/raw/master/images/AML_compute_create.png" height="300px">

3. In the **Advanced** section enable **Provision with setup script**
   and browse to the location of the downloaded script.

<img src="https://github.com/Azure/Azure-Sentinel-Notebooks/raw/master/images/AML_compute_script.png" height="300px">

4. Click the create button to create the instance

You can view a log of the custom installation in the `/tmp/aml-setup-msticpy.log` log.