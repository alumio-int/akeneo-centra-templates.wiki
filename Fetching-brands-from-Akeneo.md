# Description

In Alumio, go to **"Integrations → Incoming → Akeneo - Fetch - Brands"**.

We use an Incoming **"Akeneo - Fetch - Brands"** to get data from the Akeneo Server. 

<img width="1078" height="873" alt="image" src="https://github.com/user-attachments/assets/06f56655-a468-442e-a461-ba6d5549efb8" />

This incoming will create a task inside Alumio with data structured as Alumio base brands.
There is a transformer inside this Incoming before processing the brand:
1. Akeneo - Prepare convert - Brand labels - To localizations.
2. Akeneo - Convert - Brand - to Alumio Base.
3. Akeneo - Filter previous - Brand.


### Akeneo - Prepare convert - Brand labels - To localizations
  * This is the transformer to convert label data from Akeneo.
  * Akeneo gives us some labels that look like this:

<img width="207" height="495" alt="image" src="https://github.com/user-attachments/assets/f34e4871-8e0c-479c-b588-11edc9a10878" />

  * As this structure is not friendly to other systems, we need to convert it to a more workable structure, which is why we use this transformer to transform it into this instead.

<img width="248" height="152" alt="image" src="https://github.com/user-attachments/assets/d39c3652-768a-4add-8a24-449ae46961ea" />

  * You can determine the entity records you want to send to the Centra brand by filling in the Environment Variable AKENEO_REFERENCE_ENTITY_BRANDS_CODE.

### Akeneo - Convert - Brand - to Alumio Base
  * This is the transformer to convert the whole brand's data into Alumio Base data.
  * Example of the Alumio base brand looks like:

<img width="303" height="445" alt="image" src="https://github.com/user-attachments/assets/6fa6e6f9-1723-4d43-9817-dd8b551b8b83" />

### Akeneo - Filter previous - Brand
  * We use this transformer to filter previously created task categories to avoid duplication.

<img width="1058" height="752" alt="image" src="https://github.com/user-attachments/assets/b280c984-62dd-415e-b511-0f417a192417" />

  * So, if there is a need to recreate a task, please remove the entity first from the storage **"Akeneo - Filter - Brands"**.