# Description

This section will explain how to properly sync all categories from Akeneo into CommerceTools System.
The step to do this is by:
1. [Fetching categories from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-categories-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Categories"**.
2. [Fetching categories from CommerceTools](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-categories-from-CommerceTools) by running the Incoming **"CommerceTools - Fetch - Categories"**.
3. [Sending category into CommerceTools](https://github.com/alumio-int/akeneo-centra-templates/wiki/Sending-categories-to-CommerceTools) by running the Route **"Akeneo Synchronize Categories to Centra"** and the Outgoing **"Centra - Send - Category"**.

You can make this automatically using scheduler in [Automatic categories synchronization setup
](https://github.com/alumio-int/akeneo-centra-templates/wiki/Automatic-categories-synchronization-setup).

The data flow between systems is as follows:
* A category created or updated inside the  Akeneo system. (Settings -> Categories)
* Alumio catches the change from the Incoming **"Akeneo - Fetch - Categories"** and creates a task.
* Alumio processed the task data to be suited to Centra using the Outgoing **"Centra - Send - Category"**.
* The data is further sent into Centra as category.

An example about the payload to Centra looks like this
<img width="680" height="379" alt="image" src="https://github.com/user-attachments/assets/b1fcb6bc-da5b-4354-bf57-21f94c555c7a" />
