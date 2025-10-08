# Description
In the Incoming section of data synchronization from the Alumio schema to the Centra system, for the first run, minimal setup is required. The key configuration to adjust is to make sure that the delta storage was empty inside this transformer "Akeneo to Centra - Products - Filter By Previous storage entities".

* Navigate to Incoming and locate the  **“Synchronize Products - Akeneo to Centra - Fetch Storage Product Model Alumio Base”** configuration.

* Open the transformer inside the incoming configurations "Akeneo to Centra - Products - Filter By Previous storage entities".

<img width="1263" height="705" alt="image" src="https://github.com/user-attachments/assets/b7af9ed2-87e2-4650-9abb-c0f2261dabff" />

* Go to the storage “Akeneo to Centra - Products - Delta Storage”.

* At the top right "..." button, select "Empty storage".

![image](https://github.com/user-attachments/assets/5087f037-329e-4d42-848b-a5a99f3f6cbc)

You only need to empty storage if this is the first sync of all products from Akeneo to Centra.