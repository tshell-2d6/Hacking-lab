# Lab Topology 
The base topography is set to practice on 2 different clients (1 Windows and 1 Linux) within the homelab. This allows to verify functionality within
both interfaces, and to take the practices to test within the main environment outside the VMs. 
Below is the selected topography of the hacking lab setup: 

```mermaid
flowchart TD
    I[Internet] --> M[Modem]
    M --> R[Router]
    R --> F[pfSense Firewall]
    F --> S[Switch - VLAN 10]
    S --> W[Windows 11]
    S --> P[Parrot OS]
    W --> V1[VirtualBox Host 1]
    P --> V2[VirtualBox Host 2]
    V1 --> ISOs[Kali, Ubuntu, pfSense, Metasploitable2]
    V2 --> ISOs

```
# Configuration
Once the ISOs are installed and the VMs are up and running, select the pfSense VM and make the following changes: 
- Go into the Network settings
- Change the adapter from NAT to Bridged Adapter
- Enable a 2nd adapter and change it to Internal Network, and call it *Internal LAN*
After the network for the firewall is configured and installed, go to the settings of each of VMs (Kali, Ubuntu, Metasploitable2, etc.) and change the network adapter to the Internal LAN Network.  
