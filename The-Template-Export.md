# Description
This guide provides step-by-step instructions on exporting the Akeneo-Centra Template in Alumio.

# Guide

* Log in to your Alumio dashboard.

* Navigate to **Integrations > Schedulers**.

![image](https://github.com/user-attachments/assets/4c5ad4a7-3650-4f71-8450-1d7deaab39df)

* Pick up the Scheduler for export. Currently, 7 Schedulers can be exported, as displayed below.

<img width="2002" height="767" alt="image" src="https://github.com/user-attachments/assets/dde536ad-44b4-4b40-bff5-89190ab35274" />

* You can export a single or multiple schedulers. 

1. For a single Scheduler, navigate to one of the configurations in **Scheduler > … (Three dots on the top right) > Export.**

![image](https://github.com/user-attachments/assets/182f5f7b-c828-4e20-aaf3-732d3553c6b2)

2. To export multiple Schedulers,  mark the checkbox **Scheduler > Export (top right).**

<img width="481" height="768" alt="image" src="https://github.com/user-attachments/assets/04c467e5-9542-4562-b731-ed5ce5f14211" />

* A .ndjson file will be downloaded.

![image](https://github.com/user-attachments/assets/9f0e9275-ccf1-4f82-918f-ca5dab783262)

**Note: The values under "System > Environment Variable" are not included when exporting and must be entered manually. These variables are required because they are used in the HTTP (API) Client.**

* You can find the Environment Variable used in **Connections > HTTP (API) Client.**
* Here is the list of HTTP (API) Clients used.

<img width="767" height="295" alt="image" src="https://github.com/user-attachments/assets/1c597df2-1e28-46fb-bcfe-27d37d0c1e55" />

* Here is the list of Environment Variables used,  you can create it on **System > Environment Variables.**

<img width="1053" height="745" alt="image" src="https://github.com/user-attachments/assets/9d981b97-3714-441a-bc20-c64a9d324ba7" />
