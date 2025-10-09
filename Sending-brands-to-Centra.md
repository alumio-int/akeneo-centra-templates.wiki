# Description 

The task that was created through Incoming "Akeneo - Fetch - Brands" will then be processed further by the Route "Synchronize Brands from Akeneo to Centra" and will be sent using the Outgoing "Centra - Send - Brand".

The sending in the Outgoing will be processed by the transformer:
1. Centra - Add global variables.
2. Centra - Check and send - Brand.

### Centra - Add global variables
  * Adding all data that you want added to Centra.

### Centra - Check and send - Brand.
  * This transformer will check the current Centra ID from the previous iteration of this transformer to determine whether we need to create or update the brand in the Centra System.

  * Example of the payload will look like this:
<img width="662" height="187" alt="image" src="https://github.com/user-attachments/assets/ea834fb9-5720-4665-9a98-635460068291" />
