## Adding
To add a new PCard Log, choose **New PCard Log** from the **PCard Logs** menu.

![pclMenu](uploads/4d62d4af092a523bfb07fe76780551cf/pclMenu.png)

That will take you to a page like:

![pcard1](uploads/a03d1f13c1118aa11a6d2dc91463f1ca/pcard1.png)

It will automatically put your name in **Entered By** and your location in the **Campus/Dept**.  Enter the last 4 digits of the PCard Number.  After you press **TAB** the Cardholder Name will fill in automatically, and if it is an employee card, it will fill in the **Card User**.  You can change the **Card User** to the name of the person who used the card if it's different.  Type in part of the person's name, and then choose from the dropdown.  You can also change the **Campus/Dept**, if you wish, also by typing part of the location and choosing from the dropdown.

Type in your **Extension** (or that of the person you are entering for), and then choose the **Cycle Period** that this PCard Log is for.

All options on this page are required.  Click **Submit** and the PCard Log will be added.

## Transactions
Once you've add the main PCard Log information, you can then enter as many transactions as you like.  **TAB** between cells.

![pcl2](uploads/46fa405cfa0df3349b2544594dde7449/pcl2.png)

**Tx Number**: The transaction number from the Bank of America Works system.  This can be left blank, if you don't know it.  It should start with TXN followed by several numbers.  If you leave TXN off, it will work, too.  The number should be accurate, so that it can be matched with the information we get from Bank of America.

**Date Purch**: The date that you used your PCard for a purchase.  You can type in the date, or use the little calendar icon to pick the date from a calendar widget.  

**Account Code**: The account code to charge the purchase to.  If you begin to type in the account code, and it's an existing code, you may choose from the dropdown.  Otherwise, type in the whole thing.

**Vendor Name**: This is where you enter the merchant from whom you purchased the item(s).  Please select from the drop down, if you can.  If the vendor isn't in the list, you may need to provide more information about the vendor in an attachment.

**Description**: Enter the description of the item(s) you purchased here.

**Amount**: Enter the total amount of the transaction.

**PO #**:  Enter the Purchase Order number, if this purchase is for an existing PO.  The vendor name on this transaction and the PO have to match.

**Travel #**: Enter the Travel number, if this purchase is included as part of a Travel Request.

**Taxed**: Check this box if taxes were paid to the vendor on this transaction.

If you wish to remove a transaction from this PCard Log, simply click **Delete** on the line you wish to remove.

## Attachments
You can attach as many documents as you like to the PCard Log.  *Make sure that the file name has only one period in it, and no dollar signs.*

![browse](uploads/1151d0fdbb545afd640770c1d0b6f2e3/browse.png)

To attach a file, click on **Browse** in the top right of the page.  A File Dialog will appear and you can select the file you want from your computer.  Click Open and then **Add Attachment** on the web page.

![attach](uploads/3b001defa5e7ff6e9da6afd6e0febe9a/attach.png)

The attachments will show in a list above the transactions, like above.  You can click on the filename link to download it to your computer.

## Paper Copy
![mail](uploads/dfe6b1a13c19530e4c2c66fdc433d026/mail.png)
To get a copy of the PCard Log, simply click on the email icon.

## Mark Approval
Once the PCard Log has all your transactions and attachments, you will need to approve it so that it moves on to the next person in the process.

![pcl3](uploads/78fb39ea1c178832aa4bf3bb97cbd211/pcl3.png)

Towards the top of the screen you will see a section that looks like the above image.  You can type in a message, if you like, and then click **Submit Approval**.  After you mark approval, you will no longer be able to make changes.  (See [Modify/Cancel](#modifycancel), below.)  

If you are not the originator, you may change the drop down from **Approve** to **Reject**.  If you Reject a PCard Log, it will be returned to the originator.  If you enter a message, it will show in the **Notes** tab.

If you are marking **Coding** Approval, the system will ask if you want to add any account codes that don't exist.  If you click on Cancel, the approval will be aborted.  If you click on OK, the account codes will be added to the general ledger.

If you are marking **Vendor** Approval, the PCard Log was routed to you because the Vendor doesn't exist in Compass.  Before you mark, you will need to add the Vendor in Compass, and then select the vendor on the transaction line.  Then you will be able to mark approval.

If you are marking **Accounts Payable** Approval, each **Tx Number** is required.

## Modify/Cancel
**Modify** will return a PCard Log to you so that you can make changes.  Then, when you approve it again, it will re-route so that your changes can be approved.

**Cancel** will cancel this PCard Log.

## Routing
The PCard Log will route as follows:
* Cardholder (if different from the Originator)
* Supervisor
* Campus Administrator, if not the Supervisor
* Funding 
* Vendor, if a new Vendor
* Coding, for account codes that don't exist
* Accounts Payable

## List
The **PCard Logs/List** menu option will let you view all PCard Logs you have access to.  From the list, you can click on the number and you will see the PCard Log view.