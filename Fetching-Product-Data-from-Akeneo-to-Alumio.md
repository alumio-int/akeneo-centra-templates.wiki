## Description

Akeneo has a different structure from Centra regarding product data structure. There is a relationship between products and product models that will be transformed into products and product variants in Centra.
We make an Alumio base product model to accommodate this.

An example of this structure is as follows:

![image](https://github.com/user-attachments/assets/d7bfa468-8033-4a17-9884-cf9c0501c3fe)

Please note that a product model in the Alumio base can have child products, which differ from the Alumio product model itself, and can also include a variant that represents the product of that product model.

This section will explain how to properly fetch all product data from Akeneo. The step to do this is:
1. [Fetch variants of Product from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-variants-of-Product-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Products with parent"**.
2. [Fetch parent Product Model from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-parent-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Product Models without parent"**.
3. [Fetch children Product Model from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-children-Product-Model-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Product Models with parent"**.
4. [Fetching Simple Products from Akeneo](https://github.com/alumio-int/akeneo-centra-templates/wiki/Fetching-Simple-Products-from-Akeneo) by running the Incoming **"Akeneo - Fetch - Simple products or products without parent"**.

You can make this at once using the scheduler in [Automatic fetch complex product data from Akeneo to Alumio](https://github.com/alumio-int/akeneo-centra-templates/wiki/Automatic-fetching-product-data-from-Akeneo-to-Alumio).