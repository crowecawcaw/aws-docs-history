

# Creating the output

The setup for the output is identical for both roles (caller or listener), except for the **SRT Connection Mode**

1. In the Elemental Live event, go to **Output Groups**, then to **Reliable TS**.

1. Choose **Add Output** to create an output in this Reliable TS output group.

1. Set **Delivery Protocol** to **SRT**.

1. Set **SRT Connection Mode** to the mode for Elemental Live—**Caller** or **Listener**.

1. Complete the fields for the primary destination:
   + **Primary Destination/Amazon Resource Name**: The value depends on the SRT connection mode:
     + If Elemental Live is the caller, enter the IP address and port on the downstream system, as shown in the following example:

       `srt://192.168.1.2:5000`
     + If Elemental Live is the listener, enter an address in the same format. Elemental Live uses only the port. It listens for the SRT caller on that port on the Elemental Live node, and it ignores the IP address. The downstream system must connect to the IP address of the Elemental Live node and to that port.
   + **Interface**: Optional. See the tooltip.
   + **Latency**: Enter the value that you decided to use.
   + **Encryption**: Choose **None**, or choose an level.
   + **Key Value /Passphrase:** If you chose an encryption level, enter the passphrase that you decided to use.

1. Complete the fields for the secondary destination, if you decided to deliver redundant streams.