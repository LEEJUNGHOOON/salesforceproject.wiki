# APEX & SOQL Document


이 문서는 Apex 클래스 및 SOQL 쿼리의 중요한 부분을 정리한 문서입니다. 특히 기술자(기사) 필터링 및 작업 배정 관련 로직을 자세히 다룹니다. 아래 각 클래스별 주요 목적, API/쿼리 통합 사항, 그리고 핵심 코드 부분을 확인할 수 있습니다.

---

## 1. LeadLocationController

**목적:**  
Lead 및 Work__c 레코드의 위치 정보를 조회합니다.

### 주요 API/쿼리 통합

- **getLeadLocations:**  
  - Lead 레코드 중 위도와 경도가 null이 아닌 항목을 CreatedDate 내림차순으로 조회  
- **getInstalledStoreLocations:**  
  - Work__c 레코드 중 Status__c가 '작업완료'인 항목 중 위도와 경도가 null이 아닌 항목을 조회

### 중요한 코드 부분

```javascript
public with sharing class LeadLocationController {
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
    
    @AuraEnabled(cacheable=true)
    public static List<Work__c> getInstalledStoreLocations() {
        return [
            SELECT Id, Name, Address__c, Latitude__c, Longitude__c
            FROM Work__c
            WHERE Status__c = '작업완료'
              AND Latitude__c != null AND Longitude__c != null
        ];
    }
}



⸻

2. OpportunityClosedWonToWorkHandler

목적:
Opportunity의 Stage가 ‘계약 완료’로 변경되면 해당 정보를 기반으로 Work__c 레코드를 생성합니다.

주요 API/쿼리 통합
	•	Opportunity와 Work__c 간의 필드 매핑
	•	생성된 Work__c의 Status__c를 ‘기사배정대기’로 설정하여 이후 작업 배정 프로세스와 연동

중요한 코드 부분

public class OpportunityClosedWonToWorkHandler {
    
    public static void handleAfterUpdate(List<Opportunity> newOpportunities, Map<Id, Opportunity> oldOpportunityMap) {
        List<Work__c> worksToCreate = new List<Work__c>();
        
        for (Opportunity opp : newOpportunities) {
            Opportunity oldOpp = oldOpportunityMap.get(opp.Id);
            
            // Opportunity의 Stage가 계약 완료로 변경된 경우에만 처리
            if (oldOpp.StageName != '계약 완료' && opp.StageName == '계약 완료') {
                Work__c work = new Work__c();
                
                // Opportunity의 필드 값을 Work에 매핑
                work.Name = opp.Name + ' 설치';
                work.Address__c = opp.Address__c;
                work.District__c = opp.District__c;
                work.Latitude__c = opp.Latitude__c;
                work.Longitude__c = opp.Longitude__c;
                work.Scheduled_Date__c = opp.Installdate__c;
                
                work.Account__c = opp.AccountId;
                work.Opportunity__c = opp.Id;
                
                // Technician__c는 아직 할당되지 않으므로 null로 둠
                work.Technician__c = null;
                
                // Status__c를 기사배정대기로 설정
                work.Status__c = '기사배정대기';
                
                // Type__c를 '설치'로 설정
                work.Type__c = '설치';
                
                worksToCreate.add(work);
            }
        }
        
        if (!worksToCreate.isEmpty()) {
            insert worksToCreate;
        }
    }
}



⸻

3. OpportunityController

목적:
Opportunity에 제품을 추가하고 OpportunityLineItem을 조회합니다.

주요 API/쿼리 통합
	•	addProductsToOpportunity:
	•	표준 Pricebook을 조회하여 Opportunity의 Pricebook2Id를 설정
	•	CartItem 데이터를 기반으로 OpportunityLineItem 레코드를 생성
	•	Opportunity의 Amount와 StageName을 업데이트
	•	getOpportunityLineItems:
	•	관련 Opportunity의 제품 정보를 포함하여 OpportunityLineItem을 조회

중요한 코드 부분

public with sharing class OpportunityController {
    @AuraEnabled
    public static void addProductsToOpportunity(String opportunityId, List<CartItem> cartItems, Decimal totalAmount) {
        // 표준 Pricebook 조회
        List<Pricebook2> pbList = [SELECT Id FROM Pricebook2 WHERE IsStandard = true LIMIT 1];
        if (pbList.isEmpty()) {
            throw new AuraHandledException('Standard Pricebook not found.');
        }
        Pricebook2 standardPB = pbList[0];
        
        // Opportunity 조회 및 Pricebook2Id 설정 확인
        List<Opportunity> oppList = [SELECT Id, Amount, Pricebook2Id FROM Opportunity WHERE Id = :opportunityId];
        if (oppList.isEmpty()){
            throw new AuraHandledException('Opportunity not found.');
        }
        Opportunity opp = oppList[0];
        if (opp.Pricebook2Id == null) {
            opp.Pricebook2Id = standardPB.Id;
            update opp;
        }
        
        // CartItem에 있는 제품 Id 수집
        Set<Id> productIds = new Set<Id>();
        for (CartItem item : cartItems) {
            productIds.add(item.productId);
        }
        
        // 표준 Pricebook에 해당하는 PricebookEntry 조회
        List<PricebookEntry> pbeList = [SELECT Id, Product2Id FROM PricebookEntry 
                                        WHERE Pricebook2Id = :standardPB.Id 
                                        AND Product2Id IN :productIds];
        Map<Id, PricebookEntry> prodToPbeMap = new Map<Id, PricebookEntry>();
        for (PricebookEntry pbe : pbeList) {
            prodToPbeMap.put(pbe.Product2Id, pbe);
        }
        
        List<OpportunityLineItem> oliList = new List<OpportunityLineItem>();
        for (CartItem item : cartItems) {
            PricebookEntry pbe = prodToPbeMap.get(item.productId);
            if (pbe != null) {
                OpportunityLineItem oli = new OpportunityLineItem();
                oli.OpportunityId = opportunityId;
                oli.PricebookEntryId = pbe.Id;
                oli.UnitPrice = item.price;
                oli.Quantity = item.quantity;
                oliList.add(oli);
            }
        }
        if (!oliList.isEmpty()) {
            insert oliList;
        }
        
        // Opportunity 업데이트: 총합에 12와 3을 곱한 값을 Amount에 할당
        opp.Amount = totalAmount * 12 * 3;
        opp.StageName = '체험판 요청';
        update opp;
    }
    
    @AuraEnabled(cacheable=true)
    public static List<OpportunityLineItem> getOpportunityLineItems(Id oppId) {
        return [
            SELECT Id, Quantity,
                   PricebookEntry.Product2Id,
                   PricebookEntry.Product2.Name,
                   PricebookEntry.Product2.DisplayUrl
            FROM OpportunityLineItem
            WHERE OpportunityId = :oppId
        ];
    }
    
    // 내부 클래스: CartItem (wrapper 없이)
    public class CartItem {
        @AuraEnabled public String productId { get; set; }
        @AuraEnabled public Decimal price { get; set; }
        @AuraEnabled public Integer quantity { get; set; }
    }
}



⸻

4. ProductController

목적:
활성화된 제품(Product2) 및 제품 상세 정보를 조회합니다.

주요 API/쿼리 통합
	•	getProducts:
	•	활성 제품을 조회하며, 표준 Pricebook의 UnitPrice도 하위 쿼리로 포함
	•	getProductDetail:
	•	특정 제품의 상세 정보(설명, DisplayUrl 등)를 조회

중요한 코드 부분

public with sharing class ProductController {
    @AuraEnabled(cacheable=true)
    public static List<Product2> getProducts() {
        return [SELECT Id, Name, DisplayUrl,
                (SELECT UnitPrice FROM PricebookEntries WHERE Pricebook2.IsStandard = true LIMIT 1)
                FROM Product2
                WHERE IsActive = TRUE];
    }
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
}



⸻

5. TechnicianWorkController

목적:
현재 로그인한 사용자의 Technician 레코드를 조회한 후, 선택한 날짜에 해당하는 Work__c 레코드를 반환합니다.

주요 API/쿼리 통합
	•	getWorksForDate:
	•	현재 사용자의 Technician 레코드를 조회
	•	선택한 날짜의 00:00부터 다음 날 00:00 전까지의 Work__c 레코드를 조회 (Status__c가 ‘작업완료’가 아닌 경우)

중요한 코드 부분

public without sharing class TechnicianWorkController {
    @AuraEnabled(cacheable=true)
    public static List<Work__c> getWorksForDate(Date selectedDate) {
        List<Technician__c> techList = [SELECT Id FROM Technician__c WHERE User__c = :UserInfo.getUserId() LIMIT 1];
        if (techList.isEmpty()){
            throw new AuraHandledException('현재 사용자에 대한 Technician 레코드가 존재하지 않습니다.');
        }
        Technician__c tech = techList[0];
        
        DateTime startDT = DateTime.newInstance(selectedDate, Time.newInstance(0, 0, 0, 0));
        DateTime endDT = startDT.addDays(1);
        
        List<Work__c> workList = [
            SELECT Id, Name, District__c, Scheduled_Date__c, Status__c,
                   Latitude__c, Longitude__c, Address__c
            FROM Work__c
            WHERE Technician__c = :tech.Id 
              AND Scheduled_Date__c >= :startDT
              AND Scheduled_Date__c < :endDT
              AND Status__c != '작업완료'
            ORDER BY Scheduled_Date__c ASC
        ];
        return workList;
    }
}



⸻

6. WorkAssignmentController

목적:
작업(Work__c) 배정 대기 상태의 레코드를 관리하고, 기술자(기사) 필터링 및 작업 배정 로직을 수행합니다.

주요 API/쿼리 통합
	•	getWorksWaitingAssignment:
	•	Status__c가 ‘기사배정대기’인 Work__c 레코드를 조회
	•	getTechniciansByWorkDistrictAll_NoWrapper:
	•	선택한 Work 레코드의 District__c에 해당하는 기술자 후보를 조회
	•	후보 기술자 중 해당 날짜에 이미 배정된 작업과 근무시간 정보를 고려하여 각 기술자의 availability와 progress(배정된 작업수 대비 진행률)를 계산
	•	assignWorkToTechnician:
	•	Work 레코드의 상태가 ‘기사배정대기’인 경우에 한해 지정한 기술자에게 작업을 배정

특히 기사 필터링 관련 상세 코드

public with sharing class WorkAssignmentController {
    
    @AuraEnabled(cacheable=true)
    public static List<Map<String, Object>> getTechniciansByWorkDistrictAll_NoWrapper(Id workId) {
        List<Map<String, Object>> resultList = new List<Map<String, Object>>();
        
        // 1. 선택한 Work 레코드 조회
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
        
        // 2. 후보 기사 조회: Assigned_Districts__c에 Work의 District__c 포함
        List<Technician__c> candidates = [
            SELECT Id, Name, Assigned_Districts__c, User__r.SmallPhotoUrl
            FROM Technician__c
            WHERE Assigned_Districts__c INCLUDES(:workRecord.District__c)
        ];
        if (candidates.isEmpty()) {
            return resultList;
        }
        Set<Id> candidateIds = new Set<Id>();
        for (Technician__c t : candidates) {
            candidateIds.add(t.Id);
        }
        
        // 3. 해당 날짜에 배정된 작업 조회 ('작업완료' 제외)
        Date workDate = workStart.date();
        DateTime dayStart = DateTime.newInstance(workDate, Time.newInstance(0, 0, 0, 0));
        DateTime dayEnd = dayStart.addDays(1);
        List<Work__c> assignments = [
            SELECT Id, Technician__c, Scheduled_Date__c
            FROM Work__c
            WHERE Technician__c IN :candidateIds
              AND Scheduled_Date__c >= :dayStart
              AND Scheduled_Date__c < :dayEnd
              AND Status__c != '작업완료'
        ];
        Map<Id, List<DateTime>> techAssignments = new Map<Id, List<DateTime>>();
        for (Work__c w : assignments) {
            if (w.Scheduled_Date__c != null) {
                if (!techAssignments.containsKey(w.Technician__c)) {
                    techAssignments.put(w.Technician__c, new List<DateTime>());
                }
                techAssignments.get(w.Technician__c).add(w.Scheduled_Date__c);
            }
        }
        
        // 4. 기술자 근무시간 조회 (Technician_Working_Hours__c 오브젝트 사용)
        String dayShort = workStart.format('E');
        String dayType = (dayShort == 'Sat' || dayShort == 'Sun') ? 'Weekend' : 'Weekday';
        List<Technician_Working_Hours__c> workHoursList = [
            SELECT Technician__c, Day_Type__c, Start_Time__c, End_Time__c
            FROM Technician_Working_Hours__c
            WHERE Technician__c IN :candidateIds
              AND Day_Type__c = :dayType
        ];
        Map<Id, Technician_Working_Hours__c> techWorkingHours = new Map<Id, Technician_Working_Hours__c>();
        for (Technician_Working_Hours__c wh : workHoursList) {
            techWorkingHours.put(wh.Technician__c, wh);
        }
        
        // 5. Availability 계산: 시간 충돌 및 근무시간 체크 + progress 계산 (최대 5개 기준)
        Time workStartTime = workStart.time();
        Time workEndTime = workEnd.time();
        for (Technician__c tech : candidates) {
            String availability = '가능';
            Boolean conflict = false;
            if (techAssignments.containsKey(tech.Id)) {
                for (DateTime assignStart : techAssignments.get(tech.Id)) {
                    DateTime assignEnd = assignStart.addHours(2);
                    if (assignStart < workEnd && assignEnd > workStart) {
                        conflict = true;
                        break;
                    }
                }
            }
            if (conflict) {
                availability = '다른작업중';
            } else if (techWorkingHours.containsKey(tech.Id)) {
                Technician_Working_Hours__c wh = techWorkingHours.get(tech.Id);
                if (!(wh.Start_Time__c <= workStartTime && wh.End_Time__c >= workEndTime)) {
                    availability = '근무시간 아님';
                }
            } else {
                availability = '근무시간 아님';
            }
            // progress 계산: 해당 날짜에 배정된 work 수 / 5 (최대 5개)
            Integer count = techAssignments.containsKey(tech.Id) ? techAssignments.get(tech.Id).size() : 0;
            Integer progress = Math.min(Math.round((Decimal.valueOf(count) / 5) * 100), 100);
            
            Map<String, Object> techMap = new Map<String, Object>();
            techMap.put('technicianId', tech.Id);
            techMap.put('Name', tech.Name);
            techMap.put('Assigned_Districts__c', tech.Assigned_Districts__c);
            techMap.put('availability', availability);
            techMap.put('photoUrl', tech.User__r != null ? tech.User__r.SmallPhotoUrl : null);
            techMap.put('progress', progress);
            resultList.add(techMap);
        }
        return resultList;
    }
    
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
}



⸻

7. WorkOpportunityProductController

목적:
Work__c 레코드에 연결된 Opportunity의 제품 정보를 조회합니다.

주요 API/쿼리 통합
	•	getOpportunityProducts:
	•	Work 레코드를 통해 관련 Opportunity Id를 얻고, 해당 Opportunity의 OpportunityLineItem을 조회 (제품 이름과 DisplayUrl 포함)

중요한 코드 부분

public with sharing class WorkOpportunityProductController {
    @AuraEnabled(cacheable=true)
    public static List<OpportunityLineItem> getOpportunityProducts(Id workId) {
        // Work 레코드를 조회하여 관련 Opportunity Id를 가져옴
        Work__c workRec = [SELECT Opportunity__c FROM Work__c WHERE Id = :workId LIMIT 1];
        if (workRec.Opportunity__c == null) {
            return new List<OpportunityLineItem>();
        }
        // 해당 Opportunity의 제품들을 조회 (Product의 Name과 DisplayUrl 포함)
        return [
            SELECT 
                Id, 
                Quantity, 
                TotalPrice, 
                UnitPrice, 
                PricebookEntry.Product2.Name,
                PricebookEntry.Product2.DisplayUrl
            FROM OpportunityLineItem 
            WHERE OpportunityId = :workRec.Opportunity__c
        ];
    }
}



⸻

공통 패턴
	•	Apex 클래스와 SOQL 쿼리:
각 클래스는 필요한 데이터를 SOQL 쿼리로 조회하며, @AuraEnabled 메서드를 통해 Lightning 컴포넌트와 통신합니다.
	•	상태 및 필터링 조건:
	•	Lead와 Work__c 레코드는 위치(위도, 경도)가 null이 아닌 경우에만 조회
	•	Work__c 레코드는 작업 상태, 예정 시간, 그리고 기사(Technician) 필터링 조건에 따라 조회됩니다.
	•	기사 필터링:
WorkAssignmentController의 getTechniciansByWorkDistrictAll_NoWrapper 메서드는
	•	선택한 작업의 District__c를 기준으로 후보 기술자를 조회하고,
	•	해당 날짜에 이미 배정된 작업과 기술자의 근무시간을 체크하여 각 기술자의 배정 가능 여부(availability)와 진행률(progress)을 계산합니다.

⸻

이 문서는 Apex 및 SOQL 쿼리의 핵심 부분과 특히 기술자(기사) 필터링 로직을 포함한 주요 코드를 정리한 것입니다. 보다 상세한 내용은 소스 코드를 참조하시기 바랍니다.

