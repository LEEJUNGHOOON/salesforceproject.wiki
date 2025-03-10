# Apex & SOQL Query Documentation

## Overview

This document provides an overview of the key Apex classes and SOQL queries used in the system. It focuses on filtering technicians, assigning work, handling leads, managing opportunities, and integrating external APIs.

## 1. Lead Management

### Fetching Lead Locations

Retrieves leads with valid geographic coordinates.

```apex
@AuraEnabled(cacheable=true)
public static List<Lead> getLeadLocations() {
    return [
        SELECT Id, Name, Address__c, Latitude__c, Longitude__c, Flag__c,
               TableOrder__c, Primary__c
        FROM Lead
        WHERE Latitude__c != null AND Longitude__c != null
        ORDER BY CreatedDate DESC
    ];
}
```

### Updating Lead Records via Apex

Updates Lead information when a new address is selected.

```apex
@AuraEnabled
public static void updateLeadRecord(Id leadId, String lat, String lon, String address, String district) {
    Lead lead = [SELECT Id FROM Lead WHERE Id = :leadId LIMIT 1];
    lead.Latitude__c = lat;
    lead.Longitude__c = lon;
    lead.Address__c = address;
    lead.District__c = district;
    update lead;
}
```

## 2. Work Management

### Fetching Installed Store Locations

Retrieves completed installations.

```apex
@AuraEnabled(cacheable=true)
public static List<Work__c> getInstalledStoreLocations() {
    return [
        SELECT Id, Name, Address__c, Latitude__c, Longitude__c
        FROM Work__c
        WHERE Status__c = '작업완료'
          AND Latitude__c != null AND Longitude__c != null
    ];
}
```

### Filtering & Assigning Technicians

Retrieves available technicians based on district and schedule.

```apex
@AuraEnabled(cacheable=true)
public static List<Map<String, Object>> getTechniciansByWorkDistrictAll_NoWrapper(Id workId) {
    List<Map<String, Object>> resultList = new List<Map<String, Object>>();
    Work__c workRecord = [
        SELECT Id, District__c, Scheduled_Date__c 
        FROM Work__c 
        WHERE Id = :workId 
        LIMIT 1
    ];
    if (workRecord.Scheduled_Date__c == null) {
        return resultList;
    }
    DateTime workStart = workRecord.Scheduled_Date__c;
    DateTime workEnd = workStart.addHours(2);
    List<Technician__c> candidates = [
        SELECT Id, Name, Assigned_Districts__c, User__r.SmallPhotoUrl
        FROM Technician__c
        WHERE Assigned_Districts__c INCLUDES(:workRecord.District__c)
    ];
    if (candidates.isEmpty()) {
        return resultList;
    }
    for (Technician__c tech : candidates) {
        Map<String, Object> techMap = new Map<String, Object>();
        techMap.put('technicianId', tech.Id);
        techMap.put('Name', tech.Name);
        techMap.put('availability', '가능');
        techMap.put('photoUrl', tech.User__r != null ? tech.User__r.SmallPhotoUrl : null);
        resultList.add(techMap);
    }
    return resultList;
}
```

### Assigning Work to a Technician

Updates the work record to assign a technician.

```apex
@AuraEnabled
public static String assignWorkToTechnician(Id workId, Id technicianId) {
    Work__c workRecord = [
        SELECT Id, Status__c 
        FROM Work__c 
        WHERE Id = :workId 
        LIMIT 1
    ];
    if (workRecord.Status__c != '기사배정대기') {
        throw new AuraHandledException('해당 작업은 이미 배정되었거나 배정할 수 없는 상태입니다.');
    }
    workRecord.Technician__c = technicianId;
    workRecord.Status__c = '배정완료';
    update workRecord;
    return '작업이 성공적으로 배정되었습니다.';
}
```

## 3. Opportunity Management

### Adding Products to an Opportunity

Links selected products to an Opportunity record.

```apex
@AuraEnabled
public static void addProductsToOpportunity(String opportunityId, List<CartItem> cartItems, Decimal totalAmount) {
    List<Pricebook2> pbList = [SELECT Id FROM Pricebook2 WHERE IsStandard = true LIMIT 1];
    if (pbList.isEmpty()) {
        throw new AuraHandledException('Standard Pricebook not found.');
    }
    Pricebook2 standardPB = pbList[0];
    Opportunity opp = [SELECT Id, Amount FROM Opportunity WHERE Id = :opportunityId];
    opp.Amount = totalAmount * 12 * 3;
    opp.StageName = '체험판 요청';
    update opp;
}
```

### Fetching Opportunity Products

Retrieves products associated with an Opportunity.

```apex
@AuraEnabled(cacheable=true)
public static List<OpportunityLineItem> getOpportunityProducts(Id workId) {
    Work__c workRec = [SELECT Opportunity__c FROM Work__c WHERE Id = :workId LIMIT 1];
    if (workRec.Opportunity__c == null) {
        return new List<OpportunityLineItem>();
    }
    return [
        SELECT Id, Quantity, TotalPrice, UnitPrice, 
               PricebookEntry.Product2.Name, PricebookEntry.Product2.DisplayUrl
        FROM OpportunityLineItem 
        WHERE OpportunityId = :workRec.Opportunity__c
    ];
}
```

## 4. Product Management

### Fetching Active Products

Retrieves active products along with pricing details.

```apex
@AuraEnabled(cacheable=true)
public static List<Product2> getProducts() {
    return [
        SELECT Id, Name, DisplayUrl, 
               (SELECT UnitPrice FROM PricebookEntries WHERE Pricebook2.IsStandard = true LIMIT 1) 
        FROM Product2 WHERE IsActive = TRUE
    ];
}
```

### Fetching Product Details

Retrieves details for a single product.

```apex
@AuraEnabled(cacheable=true)
public static Product2 getProductDetail(String recordId) {
    return [
        SELECT Id, Name, Description, DisplayUrl,
               (SELECT UnitPrice FROM PricebookEntries WHERE Pricebook2.IsStandard = true LIMIT 1)
        FROM Product2
        WHERE Id = :recordId
        LIMIT 1
    ];
}
```

## Summary

This document details the Apex methods and SOQL queries used for:

- Managing Leads and Locations
- Assigning and Filtering Technicians
- Handling Opportunities and Products

These integrations ensure efficient management of sales, work assignments, and technician allocation within the Salesforce environment.

