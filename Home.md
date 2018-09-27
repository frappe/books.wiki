# Frappe Accounting
Simple desktop accounting software for everyone

Frappe Accounting is a simple JS based software designed for business owners to manage their accounting and finances. It works offline, and stores the data in a local file which is portable. It works on all the major operating systems like macOS, Linux and Windows.

## Setting Up

When you first launch Frappe Accounting, you are presented with the Setup Wizard. The first slide sets up the folder where you want to store the database file.
![image](https://user-images.githubusercontent.com/9355208/46083685-935c1580-c1bf-11e8-8b45-7ab2ecdf7c79.png)

Second slide sets up the country you are based in.
![image](https://user-images.githubusercontent.com/9355208/46083725-aa026c80-c1bf-11e8-98e3-0aa0ebc87166.png)

Third slide sets up the Company information. The Company Name will become the name of your database file. For e.g, if you select `TennisMart` as your 'Company Name' then the application will make `tennisMart.db` as your database file which will be stored in the folder you selected in the first slide.
![image](https://user-images.githubusercontent.com/9355208/46083809-cdc5b280-c1bf-11e8-8f3d-0dd62079c402.png)


## Chart of Accounts

After completing the setup, you are presented with Chart of Accounts which is bootstrapped for you based on the country you selected in the Setup Wizard.

![image](https://user-images.githubusercontent.com/9355208/46086723-5b0c0580-c1c6-11e8-8638-fe6223f57b14.png)

## Masters

You can manage your Master Data like Item, Party and Taxes from the sidebar. Click on the sidebar link to go to the list view.

### Party

A Party is someone with whom you'll be doing transactions with. A Party can be a Customer or a Supplier. The Default Account is where the transactions will be booked. You can set different account for each Party.
![image](https://user-images.githubusercontent.com/9355208/46093738-bd203700-c1d5-11e8-932a-5d1e137d7db7.png)

### Item

An Item is your company's Product or Service. You can create an Item for each physical good or service that you offer to your Customers.

Item Properties:
- **Item Name**: Name of your product or service. Must be unique.
- **Unit**: The Unit of Measure of your Item. Kg, Litre, or No
- **Rate**: Selling Price of your Item
- **Description**: More details about your Item, which will be printed in the Invoice

You also need to set the Income Account, where your income will be booked for this Item. You can also set the Tax which should be applied while making an Invoice.

![image](https://user-images.githubusercontent.com/9355208/46093837-125c4880-c1d6-11e8-9c8b-a3b8a3754314.png)

### Taxation

In Frappe Accounting, Taxes is managed via templates. A Tax contains a list of Tax Detail which contain Tax Account and Rate. You can create different Taxes for your Items and set them in the Item Master.
![image](https://user-images.githubusercontent.com/9355208/46093951-551e2080-c1d6-11e8-921a-7798726a3c0b.png)

## Transactions

### Invoicing

An Invoice is a bill that you send to your customers, against which the customer processes the payment. When you submit an Invoice, income is booked against the Customer Account.

Frappe Accounting applies Tax to each Item separately and then clubs them together in the Invoice.

![image](https://user-images.githubusercontent.com/9355208/46093040-f22b8a00-c1d3-11e8-9e4f-6dee58c36804.png)

After you submit the Invoice, you can view the Print. You can convert this to PDF and send it to your Customer.
![image](https://user-images.githubusercontent.com/9355208/46093618-6adf1600-c1d5-11e8-9a1d-2dd5b67f9f6e.png)

You can also view all the Ledger Entries for a particular invoice that is submitted by clicking on 'Ledger Entries' in Actions drop-down. 

### Payments

To capture a Payment from a Customer, you create a Payment. You can find the Make Payment button in the Actions dropdown of a submitted Invoice. Most of the information is fetched from the Invoice. You only need to set the Payment Account. In this case, it is set to Cash.
![image](https://user-images.githubusercontent.com/9355208/46093574-50a53800-c1d5-11e8-9c2a-6fefd4dee814.png)

## Reports

#### General Ledger Report

The General Ledger is a detailed report for all transactions posted to each account and for every transaction there is a Credit and Debit account so it lists them all up.

The report is based on Ledger Entries that are made whenever transactions are submitted. This report can be filtered by Party, Account, Type of Transaction and a Date Range.
![image](https://user-images.githubusercontent.com/9355208/46094178-eb524680-c1d6-11e8-91b4-cd68674b7689.png)

#### Sales Register

The Sales Register report shows all the Sales transactions for a given period with invoiced amount and tax details. In this report, each taxes has a separate column, so you can easily get total taxes collected for a period for each individual tax type.

![image](https://user-images.githubusercontent.com/9355208/46094405-77646e00-c1d7-11e8-9c7b-0335b14a7515.png)

