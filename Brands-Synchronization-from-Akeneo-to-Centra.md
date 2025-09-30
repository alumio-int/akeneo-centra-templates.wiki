# Description

This section will explain how to properly sync all brands from Akeneo into Centra System.
The step to do this is by:
1. [Fetching brands from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-brands-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Brands"**.
3. [Sending brands into Centra](https://github.com/alumio-int/akeneo-centra-templates/wiki/Sending-brands-to-Centra) by running the Route **"Synchronize Brands from Akeneo to Centra"** and the Outgoing **"Centra - Send - Brand"**.

You can make this automatically using scheduler in [Automatic brands synchronization setup
](https://github.com/alumio-int/akeneo-centra-templates/wiki/Automatic-brands-synchronization-setup).

The data flow between systems is as follows:
* A brand created or updated inside the Akeneo system. (Entities -> Brands)
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Brands"** and creates a task.
* Alumio processed the task data to be suited to Centra using the Outgoing **"Centra - Send - Brand"**.
* The data is further sent into Centra as Brand. 

An example about the payload to Centra looks like this
<img width="653" height="193" alt="image" src="https://github.com/user-attachments/assets/15e70099-e49a-40cb-ada1-339ec11afe96" />
