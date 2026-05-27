# Integrate Swikly as a Partner

## Set up the integration

Swikly makes it easy to integrate Swikly as a Partner App. The integration process is as follows:

* Contact us to define the partnership terms and determine the best user experience for our mutual customers.
* We add your app to the Swikly app list. Mutual customers can access it from the `Apps & integration` menu.
* We provide you with 2 dedicated Partner API keys for both sandbox and production environments. These keys allow you to use the API for all connected Swikly accounts. You MUST NOT use the Swikly account Api Key or ask our mutual client for their API Key.
* You [create a sandbox account](https://app.sandbox.swikly.com/register/) in the sandbox environment. We can assist you with the configuration if needed.
* You develop the integration using our [public API](https://api.v2.swikly.com/v1#post-/accounts/-accountId-/requests). You can contact us at any time if required.
* We create a public "integration guide" explaining how our services work together.

## How does a customer connect their Swikly account to your app?

* The customer searches for your app in the `Apps & integration` menu and selects it. Your app page is displayed with the status "Account not connected".
* Click **“Allow connection”**.

<details> 
<summary>Screenshot 1</summary>

![alt](https://github.com/user-attachments/assets/3466cb9b-9bc8-45d8-8260-925969f96f14)

</details> 

Once connected, you can manage requests for the mutual customer using your Partner API key. However, you must know the Swikly `account_id`, which is mandatory for all endpoints.

To retrieve the `account_id`, you can:

* Ask the customer to provide it manually so they can enter it into your system. Once the connection is established, the Swikly `account_id` is displayed in your app (see Screenshot 2 below).
* Retrieve it via the API: all Swikly accounts connected to your API key are available through the `GET /accounts` endpoint (see the [documentation](https://api.v2.swikly.com/v1#tag--accounts)).

<details> 
<summary>Screenshot 2</summary>

![alt](https://github.com/user-attachments/assets/e613c927-743d-4c6c-97a2-e4d602587a46)

</details>

## Sequence Diagram for Partner <-> Swikly integration

<details> 
<summary>Connect an account to partner</summary>

![alt](https://github.com/user-attachments/assets/009b922a-9ca6-47d7-9ee3-f16d603f46a9)

</details>

<details> 
<summary>Request lifecycle</summary>

![alt](https://github.com/user-attachments/assets/02c21037-7e96-4352-9006-8163e3f72d16)

</details>


<details> 
<summary>Update a Request</summary>

![alt](https://github.com/user-attachments/assets/81167d78-5441-46ff-bbef-324ae9de1a10)

</details>

<details> 
<summary>Cancel or release a Request</summary>

![alt](https://github.com/user-attachments/assets/c714ddb7-5c28-4706-a473-d62c201484c6)

</details>

<details> 
<summary>Reclaim lifecyle</summary>

![alt](https://github.com/user-attachments/assets/1a27e951-3758-46ca-8898-4b675e3ec561)

</details>

<details> 
<summary>Cancel a Reclaim</summary>

![alt](https://github.com/user-attachments/assets/bd75628f-ccaa-4914-8255-a17413a14f11)

</details>

<details> 
<summary>Refund lifecycle</summary>

![alt](https://github.com/user-attachments/assets/32824a85-eefc-497c-94b3-48cfe6f5ef3f)

</details>




