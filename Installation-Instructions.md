Installing this module requires a FedEx Developer account, which is used to create a FedEx API Key and Secret Key.
There are a number of steps here, and these screens may change over time.  Contact your FedEx account rep if you need help.

Before you start, be sure you have your FedEx account number and billing address handy.  

If you'd like to express your appreciation for this software, you may [donate here](https://www.thatsoftwareguy.com/store/index.php?main_page=index&cPath=11). 

### Installing this module in your cart
- ftp the two PHP files to your cart.
  - includes/languages/english/modules/shipping/fedexrest.php
  - includes/modules/shipping/fedexrest.php
- In your Admin panel, go to Modules > Shippping, select FedEx REST, and press the install button
- Set the parameters as desired.  Instructions for getting the API Key and Secret Key are below. 

### Getting FedEx Credentials

- Login to your [FedEx Account](https://www.fedex.com/).
- Go to the [Developer Portal](https://developer.fedex.com/api/en-us/home.html)

### Creating a Shipping Account 
You will need your account number and billing address to do this. 

If you are a contractor, note that the Create Account step needs to be done by an employee of the firm you are working for.

Here is the Create Account form: 

<img width="400" alt="fedex_add_shipping_account" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/1dd9c63a-1add-4fd9-8629-062496918c3a">

After adding the account, you will be asked to sign the EULA.

![Screenshot 2024-08-06 at 3 52 34 PM](https://github.com/user-attachments/assets/c825264f-162a-44bb-a11e-1c0d1f3bcce9)

### Creating API Keys 

- Create an Organization: Click My Projects on the left, then Create an Organization.

<kbd>
<img width="600" alt="step1" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/bfef3d38-ef66-4ea5-8424-154bb7c08623">
</kbd>

<kbd>
<img width="839" alt="step2" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/337edc20-022a-4ed1-a7e2-4c190a068db8">
</kbd>

- Answer the Questions in the Create an Organization form as follows: 
  - I NEED API ACCESS BECAUSE: I work for a company that ships with FedEx and needs to integrate FedEx APIs into their system.
  - Company Name and Company Website - your name and URL
  - Organization Name - Pick a name, such as "<Your Company> Zen Cart"
  - Skip the Invite Users step.
<img width="600" alt="step3" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/031a5147-42aa-4146-a6a4-35d918cd268c">


- At this point, you *may* have to create a Shipping Account if you do not have one set up with FedEx.  See the instructions above for doing this. 

- On the next page, Create a Project (you may also do this by clicking the My Projects link on the Purple sidebar menu). 
  - I work for a company that: Ships with FedEx and needs to integrate FedEx APIs into their system.
  - Project Name - pick a name such as "<Your Company> Zen Cart"
  - In the Select APIs area, check "Rates and Transit Times." 

<kbd>
<img width="600" alt="step4" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/e6d0d24c-ce94-416a-a71c-5bb046b5110a">
</kbd>

<kbd>
<img width="600" alt="step4b" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/c7d0f7df-be97-41b8-bf66-cceef7c60356">
</kbd>

Click the "I understand" button on the confirm popup. 

- Accept Terms on the next page

- On the Configure your Project page, select the countries you ship to and press the Create button.

- On the Project Overview page, click the Production Key tab.  You will have to create a shipping account if you don't have one.  Click "Add an Account" to do this, then see instructions above for creating an account.

<kbd>
<img width="600" alt="step5" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/193dd120-b5dc-415d-a814-fa9ecf98c472">
</kbd>

- You may have to refresh the page after creating an account, which will happen in a separate tab.
- Click the "Create" button once everything is done, and you'll get your production keys. 

<kbd>
<img width="600" alt="keys" src="https://github.com/scottcwilson/zencart_fedexrest/assets/4391638/036b9466-cbec-4dc1-b7fe-e51b05f1515d">
</kbd>


You now have an API Key and Secret Key.  Use these in the configuration screen for Zen Cart FedEx REST Shipping.

