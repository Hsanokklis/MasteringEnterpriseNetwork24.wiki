## Setting up the GNS3 Environment

### Learning Objectives 
* Create a working GNS3 Learning Environment on a PC or laptop

### Prerequisites 
* Install [Oracle VirtualBox](https://www.virtualbox.org/)

### Deliverables
* None - This is for student needs

### Resources 
* [GNS3 Documentation](https://docs.gns3.com/docs/)

***

## Lab 

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/3f660f36-f43f-46bf-8302-4bc558b9b1ed)

* Navigate to GNS3 at [http://www.gns3.com/](https://www.gns3.com/)
* Click on the **Free Download** button 
* Select, Windows, Mac, or Linux as appropriate, and the **Download** 
* Create your GNS3 Community Account as promoted, login, and then return to the download page. 

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/b0c9b049-9f07-4d98-9cca-77790fa9fe1d)

* Run the installer you downloaded and accept the default options
    * Do NOT start GNS automatically, doing so can distract new learners due to errors that will pop up.

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/5cc7fe25-6c4f-423b-9d19-59c7309b3a48)

* Navigate to the GNS3 VM download page at [https://www.gns3.com/software/download-vm](https://www.gns3.com/software/download-vm)

* **Download** the image for **VirtualBox**
* Extract (unzip) the .zip file that was downloaded - it will extract to an OVA file
* Download and launch [VirtualBox](https://www.virtualbox.org/wiki/Downloads) 
* Select **File** --> **Import Appliance** --> **Import** ([Figure 1](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/5abb6595-5aba-40c7-bbe1-ffd502297d5b)) and navigate to the .ova file that you just downloaded and unzipped. In this example, our .ova file is named **GNS3 VM.ova**. ([Figure 2](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/4b67fddc-016f-4231-b23a-847f46a2181c))

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/95161bf6-224c-4ad8-9d8d-237f72472fe7)

* Click **Finish** to accept the default appliance settings 
* Adjust the network settings of the GNS3 VM by selecting the VM and then selecting settings. 

* In the network settings, under Network Adapter 1, select the name of the host-only adapter drop-down arrow. Yes, even if the right name is already in the box. Just do it, and click OK. If you don’t do this, you will get a network error when you start the virtual machine

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/286fb462-1b7e-4ece-95fb-5d8fb6690ddf)

_I had to do this_

* Start the GNS3 VM you just installed to ensure it runs properly. This is a very lightweight version of Linux. 

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/fafecfc1-d004-439b-ae38-62e9873ab639)


![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/0e1395e2-5628-487a-bd6f-3a84909de08c)

* Launch GNS3 

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/3afbb5e9-c702-423f-85e6-023f11b56445)

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/fa948206-36f0-4fbd-af0b-2114b0180b6e)

* Next, choose how to run your GNS3 network simulations by selecting **Run Applications in a Virtual machine.** 

* Accept the defaults for the Local Server Configuration and click **Next** 
* You should get a message. Click **Next** 
* GNS3 default setting is to use VMWare by default so you will get an error. Select **OK** and choose VirtualBox 
* When you change the radio button, the GNS3 VM you imported and started in VirtualBox earlier should auto-populate. Use the default settings and click **Next**

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/9a0756ac-dc5e-4126-adc7-44592cdff132)

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/45fde4ae-451f-4416-8746-2c6c2acc7ca2)

* You should have a screen like the one in [Figure 14](https://eaglepubs.erau.edu/app/uploads/sites/10/2023/06/Picture14.png). The windows are adjustable, but the one to take note of is the “Servers Summary”. You should see your bare metal machine (In Figure 14 it is Dr. HVH) and the GNS3 VM both show green lights and details of how many resources are being used. If the server indicator light is still grey, power off the VM and restart GNS3

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/e02856d0-e871-4591-8411-29549788a2b4)












## Troubleshooting 

Error Message 

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/c742f537-82b6-4be1-ad30-34dc16a7f7fd)

Screen Display Settings

![image](https://github.com/Hsanokklis/MasteringEnterpriseNetwork24/assets/113212665/56f7a660-724f-4ad0-980a-8ca38e7aabbd)






