

# Appliance hardware requirements

A SMPTE 2022-6 input requires an Elemental Live appliance with a high-speed network interface card (NIC). Therefore, to set up a SMPTE 2022-6 input, you must create the event on one of the following appliances.


| Appliance | Network interface card (NIC) | 
| --- | --- | 
| L800 series Elemental Live appliance | 25 GbE NIC | 
| A bare-metal appliance | 25 GbE Mellanox NIC. You must make sure that the NIC is licensed for use with the Rivermax SDK. | 

**Note**  
In version 2.28.3 and later, Elemental Live raises alert 5320 (Mellanox Input Not Using Rivermax) when an input on a Mellanox network interface card (NIC) can't use the Rivermax SDK. The alert message tells you whether the license file is missing. To clear the alert, make sure that the NIC is licensed for use with the Rivermax SDK.