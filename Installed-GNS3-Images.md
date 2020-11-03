# GNS3 Images

GNS3 requires OS images to be used for each virtual device within the environment. This is unlike Cisco Packet Tracer, where the OS and devices are simulated. Templates can be created that is essentially a pre-configured virtual machine that can then be used repeatedly.

## VyOS
VyOS provides free up-to-date .iso files on their website. They also provide a guide to setup a VyOS template for GNS3.

Navigate to the "Preferences" button under "Edit". VyOS is recommended to be installed under the "QEMU" emulator. Navigate to QEMU VMs and click new to create the new template. QEMU VMs are also best run on the GNS3 VM, select that. The memory can also be upped to 512 MB. Next add the .iso file and follow through with the rest of the options, setting them to your needs.

![](https://github.com/Tetoronie/Capstone/blob/master/CapstoneGNS3Image2.PNG)

The general settings of the VyOS template created.

## Kali
Kali will be used for BGP packet crafting in this environment. It could be installed in a similar way to VyOS but the GNS3 appliance marketplace can also be used. This is a place that holds "appliances" for GNS3 which are essentially preconfigured templates for GNS3.
![](https://github.com/Tetoronie/Capstone/blob/master/CapstoneGNS3Image3.PNG)
Under "file" select "import appliance". Everything will be configured until you come to the page which needs the image files for a specified version. Clicking on a version will give a download link if the image is not found to the page. In this case it brings to a download for the Kali ISO. Once you point it towards the ISO it will install and finish creating the template.
![](https://github.com/Tetoronie/Capstone/blob/master/CapstoneGNS3Image4.PNG)


## References
* [VyOS](https://docs.vyos.io/en/crux/appendix/vyos-on-gns3.html)