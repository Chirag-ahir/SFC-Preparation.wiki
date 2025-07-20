## CPQ Adhoc

- PricebookEntry is a Junction object between Product and Pricebook 
- OpportunityProduct (OpportunityProductLineItem) is a Junction object between Opportunity and Product
- QuoteLineItem is a junction object between Quote and Product (Max creation limit 200)

Relationship between opportunity and product is many to many: OpportunityProduct or OpportunityLineItem

One Pricebook is assigned to one opportunity but multiple opportunities can be assigned to one Pricebook
One product can be assigned to multiple Pricebook and multiple Pricebook can be assigned to one product

Expected Revenue is a field on opportunity is calculated based on Probability field amount on opportunity
If Probability is 90% and Amount on Opportunity is $202,500.00 -- Then Expected revenue will be – $202,500.00 x 90% = $182,250.00
Expected Revenue and Amount fields become non-editable once any product record has been added in opportunity

You can not change the Pricebook once set it up in opportunity, once you decide which Pricebook you want to use in opportunity you need to use same Pricebook for all products you are adding, if you trying to change the Pricebook after products has been added in opportunity you will get this warning. - You have changed the price book for this opportunity. This action permanently deletes all products from the opportunity. Continue?

To sell something to customer business follows different stages of process that is called sales process, To control the opportunity stage values we create sales process by going to SetUp -> Sales -> Sales Process

A quote is the PDF document that you give to the customer, It has a list of products the customer wants to purchase, pricing information, terms and a signature area.

To use quote first enable it by going to Quote Settings -> Enable checkbox

Once you create new quote “Quote Line Items” will be copy all products from “OpportunityLineIteams” and put it in. Only one quote can be synced with an opportunity at a time.

List Price serves as the base reference price defined in the Pricebook, while the Sales Price is the adjusted final price that reflects the customer's actual cost after discounts or other pricing modifications. You can modify sales price. 

## Product rules in CPQ:

Product Rules defines the condition under which products can be included in a quote. It is used to validate product configurations, ensure compatibility between products, and prevent sales reps from creating quotes that are not possible. There are four kinds of product rules:

- Validation Rules - Confirms that a quote's product combinations or quote line field values match
predetermined conditions

- Selection Rules - Automatically adds, removes, hides, enables, or disables options in a bundle

- Filter Rules - Prefilters the products available to add to a bundle

- Alert Rules - Guides and informs through messages during configuration or pricing

What is Price Rule?<br>
Price rules are a tool for dynamically calculating product prices based on specific conditions. They automate price adjustments and update quote or quote line fields.

What is Salesforce CPQ?<br>
Salesforce CPQ is a sales tool that automates and streamlines the process of configuring products, applying pricing rules, and generating quotes. It helps businesses create accurate quotes efficiently and manage complex sales scenarios. 

What are Discount Schedules?<br>
Discount Schedules automate volume-based discounts on quote lines, offering discounts based on quantity or term (e.g., number of months, number of products purchased)

What are pricing methods in Salesforce CPQ?<br>
Pricing methods enable businesses to excel with diverse pricing methods like List, Cost, Block, and Percent of Total pricing.

What is a product bundle?<br>
A product bundle is a collection of products that are sold together as a single unit, often at a discounted price. 

What is Quote Template?<br>
Quote templates define the layout and content of your quote documents, including branding, product details, and terms and conditions. 

What is the difference between an amendment and a renewal?<br>
A renewal is a continuation of an existing contract, while an amendment involves changes to the original contract during its term. 

What is Quote?<br>
A quote is a proposed agreement with a customer, outlining the products, pricing, and terms for a potential sale.

What is Order?<br>
An order is a formal agreement resulting from the customer's acceptance of a quote, signifying their commitment to purchase.

What are different types of products in CPQ?<br>
- Stand alone products - Single products like pendrives and mice 
- Subscription products - Service Based products like Amazon
- Product Bundle - Group of products together 

What are option constraints?<br>
option constraints are rules that manage the combinations of product options within a bundle, ensuring valid configurations and preventing invalid selections.

What is Split Order?<br>
Split Order feature allows businesses to divide a single quote into multiple orders. It is particularly useful when fulfilling a large order that exceeds shipping limitations or involves multiple billing or delivery addresses. 