## Driver installation

Once GPU nodes are provisioned, follow the instruction at https://docs.alliancecan.ca/wiki/Using_cloud_vGPUs to set up GPUs on the nodes. 
Please note that the NVidia driver version installed (as of 2023/03/07) is 11.4. 
### Not tested:
Alternatively, follow https://docs.nvidia.com/datacenter/tesla/tesla-installation-notes/index.html#package-manager to install the latest drivers. 

## Configure containerd to use Nvidia runtime
Follow instruction https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#id6

### Testing installation
If you installed the Nvidida driver from Arbutus, https://docs.nvidia.com/datacenter/cloud-native/container-toolkit/install-guide.html#step-3-testing-the-installation will fail because the driver versions are mismatched. Try an image with cuda:11.4.0 will succeed. 