# Description 

The task that was created through Incoming "Akeneo - Fetch - Categories" will then processed further by the Route "Synchronize Categories - From Akeneo into CommerceTools" and will be send using this Outgoing.

This Outgoing will transform the Alumio Base Categories into Centra one and check to create or to update category with the data from this outgoing previous iteration.

The sending in the Outgoing will be processed by the transformer:
1. Centra - Add global variables
2. Centra - Prepare send - Category - Parent id from Alumio Base Category
3. Centra - Prepare send - Category - Before from Alumio Base Category 
4. Centra - Check and send - Category 

### Centra - Add global variables
  * Adding all data that you want added to Centra

### Centra - Prepare send - Category - Parent id from Alumio Base Category.
  * This transformer will check the parent and map it into Centra id.

### Centra - Prepare send - Category - Before from Alumio Base Category
  * This transformer will check if there already a previous category that was sent to Centra to keep the position from Akeneo.

### Centra - Check and send - Category 
  * This transformer will check current Centra id from previous iteration of this transformer to determine either we need to create or update the category in the Centra System
* Example of creation payload will look like this
<img width="572" height="376" alt="image" src="https://github.com/user-attachments/assets/fd81e8b8-e67f-4014-ac62-d2d64004c7f2" />

