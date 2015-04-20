## Summary

This utility takes a given SecureGive export and imports the transactions into a Rock batch and ties the contributions to a matched person record.  There are block properties that allow some flexibility in how the tool behaves (such as which PersonAliasId to use for anonymous donations).

> NOTE: At the moment, there is a rather significant deficiency in that the FundCode ids in the export file must match the Rock Account Id.  We will be changing this to use a DefinedType with DefinedValues for mapping/finding matching values.

The tool also requires that the person's Rock PersonAliasId be stored in the person's record in SecureGive.
If a match can't be found, it will not import that transaction.

## Export/Import File Format

I believe the XML file format we get from SecureGive is based on the "F1 export".  These are the fields that make up a record in the XML import file:

* IndividualID - this should match an AliasPersonId of a Person in Rock. Thankfully in Rock a person will always have that Id -- even after a merge happens (Yay!).  So once you've stitched a person's alias id to their SecureGive record you'll never need to worry about it again. 
* FundCode - this should match the ID of a FinancialAccount in Rock.
* Amount - this is the Amount for the FinancialTransactionDetail record in Rock.
* ReceivedDate - this is the TransactionDateTime for the FinancialTransaction record in Rock.
* TransactionID - this is the TransactionCode for the FinancialTransaction record in Rock.
* ReferenceNumber - store this in the Summary field of the FinancialTransactionDetail record in Rock.
* ContributionType - this must match one of the ["Tender Type"](http://rock/page/119?definedTypeId=10) values in your Rock DefinedTypes list.
* ContributorName - combine with Amount and ReceivedDate and put into the Summary field of the FinancialTransaction record in Rock.

```xml    
    <?xml version="1.0" encoding="UTF-8"?>
    <Donation>
        <Gift>
            <ChurchCode></ChurchCode>
            <IndividualID></IndividualID>
            <ContributorName></ContributorName>
            <FundName>General Offering</FundName>
            <FundCode>1</FundCode>
            <ReceivedDate>2010-12-14T15:37:36</ReceivedDate>
            <Amount>0.01</Amount>
            <TransactionID>223435</TransactionID>
            <ReferenceNumber>6054211</ReferenceNumber>
            <ContributionType>Credit Card</ContributionType>
        </Gift>
        <Gift>
            <ChurchCode></ChurchCode>
            <IndividualID>9399</IndividualID>
            <ContributorName>John Smith</ContributorName>
            <FundName>General Offering</FundName>
            <FundCode>1</FundCode>
            <ReceivedDate>2010-12-16T12:09:24</ReceivedDate>
            <Amount>1.00</Amount>
            <TransactionID>223849</TransactionID>
            <ReferenceNumber>6061363</ReferenceNumber>
            <ContributionType>Credit Card</ContributionType>
        </Gift>
        ...
    </Donation>
```