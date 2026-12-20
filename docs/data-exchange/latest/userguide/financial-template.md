

# Financial services long description template for AWS Data Exchange products

**Important**  
End of support notice: On February 28, 2028, AWS will end support for AWS Data Exchange. AWS Data Exchange will not accept new subscribers after January 15, 2027. Existing customers can continue to use AWS Data Exchange until February 28, 2028. After that date, you will no longer be able to access AWS Data Exchange resources. AWS recommends [Data as a Service (DaaS) on AWS Marketplace](https://docs.aws.amazon.com/marketplace/latest/userguide/daas-products.html) as an alternative. For more information, see [AWS Data Exchange end of support](https://docs.aws.amazon.com/data-exchange/latest/userguide/data-exchange-end-of-support.html).

When listing a product on AWS Data Exchange, you should include a long description that contains all the information necessary for subscribers to understand what your product offers. The following is template for a long description for financial services products.

```
---
## {{PRODUCT TITLE}} Data Product Overview
{{Instructions: Provide a description of the data product and what it contains in this section.
}}
---
## Use Cases
{{Instructions: Provide a handful of use-cases or guidance of best ways to utilize the data product.
}}
---
## Metadata
{{Instructions: Provide metadata of your data using a table. Examples include but are not limited to:  
}}
Description | Value 
----|-----
Update Frequency | {{YOUR INFO HERE}}
Data Source(s) | {{YOUR INFO HERE}}
Original Publisher of data | {{YOUR INFO HERE}}
Data Creation Date | {{YOUR INFO HERE}}
Data Modification Date | {{YOUR INFO HERE}}
Geographic coverage | {{YOUR INFO HERE}}
Time period coverage | {{YOUR INFO HERE}}
Is historical data “point-in-time” | {{YES OR NO}}
Data Set(s) Format(s) | {{YOUR INFO HERE}}
Raw or scraped data | {{YOUR INFO HERE}}
Key Fields | {{YOUR INFO HERE}}
Key Words | {{YOUR INFO HERE}}
Number of companies/brands covered | {{YOUR INFO HERE}}
Standard entity identifiers | {{YOUR INFO HERE, EXAMPLE BELOW}}

{{examples include(include your identifier above then delete this section)  
* CUSIP Number: A unique identification number assigned to all stocks and registered bonds in the US & Canada
* ISIN: An International Securities Identification Number that uniquely identifies a specific securities issue (a series of stocks/bonds offered to raise funds from investors)
* RIC: The Reuters Instrument Code is used to identify financial instruments/indices used in Refinitiv financial information networks 
* Bloomberg ID: 12-digit alpha-numeric ID used to identify securities
* D-U-N-S Number: 9-digit identifier assigned to businesses by Dun & Bradstreet}}

---
## Tables
{{If this section is applicable, you can make a table and include information such as:

Description | Identifier | Format | Frequency
----|-----
FX FWD | FIGI | .CSV | Intraday
USD Deposits | CUSIP | .txt | End of Day
Interest Rate Swaps | ISIN | .json | Daily
Basis Swaps | CUSIP | .xml | Intraday
}}
---
## Key Data Points
{{Examples of key data points include: 

* Symbol: Ticker symbol for the security
* Exchange: Exchange MIC identifier
* Currency: Trading currency code
* Open: Opening price for the day
* High: High price for the day
* Low: Low price for the day
* Last: Last price for the day
* Volume: Trading volume for the day
* Split Ratio: Ratio of new number of shares to old on the effective date
* Cash Dividend: Cash dividend amount on the ex-dividend date
* Dividend amount:
* Extra dividends:
* Total dividends paid this year:
* Effective dates:
* Textual descriptions of special dividends:
* Dividend Currency: Currency for the cash dividend}}

---
## Additional Information


* [Data Source] ({{ADD LINK HERE}})
* [Data Due Diligence Questionnaire] ({{ADD LINK HERE}})

* [Link to Corresponding ADX Trial Product/ Link to Corresponding ADX Paid Product] ({{ADD LINK HERE}})

---
## Pricing Information{{
If you would like to tell your subscribers that you would like them to inquire for custom pricing 
(ie you price based on other variables), you can explain here.
}}
---
## Regulatory and Compliance Information
{{If this section is applicable, provide an overview of the regulatory guidance and 
    compliance for use of this product.  Are there exemptions that need to be linked in order for 
    the data product to be published?
}}
---
## Subscription Verification Request Information
{{If you are enabling subscription verification for your products, you may elect to indicate 
the information that you will require from the prospective subscriber i.e., EIN number, # of applications, 
# of users, # of Regions, etc.
}}
---
## Need Help?
{{* If you have questions about our products, contact us using the support information below. }}

---
## About Your Company
{{Provide a description and/or link about your company}}
* [Company Fact Sheet] ({{ADD LINK HERE}})
```