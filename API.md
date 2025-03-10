# API Document

```
# API Documentation for LWC Mapping & Lead Management Components

This document provides an overview of the API-related interactions within several Lightning Web Components (LWCs). It covers how Salesforce data is retrieved and updated using Apex and Lightning Data Service, as well as how external mapping services (Leaflet, Nominatim, GeoJSON) are integrated. Important code segments are included to highlight the key API calls and interactions.

---

## 1. LeadLocationUpdate Component

**Purpose:**
Updates a Lead record’s location details by fetching address data from the Nominatim API and updating the record via an Apex method.

### Key API Integrations

- **Lightning Data Service (LDS) – `getRecord`:**
  Retrieves the current Lead data using selected fields.
- **Apex Method – `updateLeadRecord`:**
  Invoked to update the Lead record with the new location details.
- **External API – Nominatim Search:**
  Uses `fetch` to search for addresses based on user input.
- **User Feedback – Toast Notifications:**
  Uses `ShowToastEvent` to notify the user of success or errors.

### Important Code Segments

#### Retrieve Lead Data using `@wire(getRecord)`
```javascript
@wire(getRecord, {
    recordId: '$recordId',
    fields: [LATITUDE_FIELD, LONGITUDE_FIELD, ADDRESS_FIELD, DISTRICT_FIELD]
})
wiredLead({ error, data }) {
    if (data) {
        console.log('✅ 기존 리드 데이터:', data);
    } else if (error) {
        console.error('❌ 리드 데이터 가져오기 실패:', error);
    }
}
```

**Fetch Address Search Results from Nominatim API**

```
handleSearch() {
    if (this.searchKey) {
        const endpoint = `https://nominatim.openstreetmap.org/search?format=json&q=${encodeURIComponent(this.searchKey)}`;
        fetch(endpoint, {
            headers: { 'Accept': 'application/json' }
        })
        .then(response => response.json())
        .then(data => {
            this.results = data;
        })
        .catch(error => {
            console.error('검색 중 오류 발생:', error);
            this.dispatchEvent(new ShowToastEvent({
                title: 'Error',
                message: '검색 중 오류가 발생했습니다.',
                variant: 'error'
            }));
        });
    }
}
```

**Update Lead Record via Apex**

```
handleUpdate() {
    updateLeadRecord({
        leadId: this.recordId,
        lat: this.selectedLat,
        lon: this.selectedLon,
        address: this.selectedAddress,
        district: this.district
    })
    .then(result => {
        this.dispatchEvent(new ShowToastEvent({
            title: 'Success',
            message: '리드가 성공적으로 업데이트되었습니다.',
            variant: 'success'
        }));
        window.location.reload();
    })
    .catch(error => {
        console.error('리드 업데이트 오류:', error);
        this.dispatchEvent(new ShowToastEvent({
            title: 'Error',
            message: '리드 업데이트 중 오류가 발생했습니다.',
            variant: 'error'
        }));
    });
}
```

---

**2. LeadMap Component**

**Purpose:**

Allows users to select a location on a map and create a new Lead record using mapping data.

**Key API Integrations**

•	**Lightning Data Service – createRecord:**

Creates a new Lead record with location data.

•	**External API – Nominatim Reverse Geocoding:**

Converts clicked map coordinates into a human-readable address.

•	**Static Resource Loader:**

Loads Leaflet.js for map functionalities.

•	**User Feedback – Toast Notifications:**

Notifies users of errors or success during record creation.

**Important Code Segments**

**Reverse Geocoding to Retrieve Address**

```
async getAddressFromLatLng(lat, lng) {
    try {
        const response = await fetch(`https://nominatim.openstreetmap.org/reverse?format=json&lat=${lat}&lon=${lng}`);
        if (!response.ok) {
            throw new Error(`HTTP Error: ${response.status}`);
        }
        const data = await response.json();
        this.address = data.display_name || '주소를 찾을 수 없습니다.';
        // Extract district info from address parts
        const addressParts = this.address.split(',').map(part => part.trim());
        this.district = addressParts.length >= 4 ? addressParts[addressParts.length - 4] : '알 수 없음';
    } catch (error) {
        console.error('❌ Address conversion failed:', error);
        this.address = '주소를 찾을 수 없습니다.';
        this.district = '알 수 없음';
    }
}
```

**Create Lead Record via Lightning Data Service**

```
handleSave() {
    if (!this.company || !this.address || !this.latitude || !this.longitude) {
        this.dispatchEvent(new ShowToastEvent({
            title: 'Error',
            message: '회사명, 주소, 위도, 경도를 모두 입력해야 합니다!',
            variant: 'error'
        }));
        return;
    }

    const fields = {};
    fields[NAME_FIELD.fieldApiName] = this.company || 'Default Name';
    fields[COMPANY_FIELD.fieldApiName] = this.company || 'Unknown Company';
    fields[ADDRESS_FIELD.fieldApiName] = this.address || 'No Address';
    fields[LATITUDE_FIELD.fieldApiName] = this.latitude ? parseFloat(this.latitude) : 0.0;
    fields[LONGITUDE_FIELD.fieldApiName] = this.longitude ? parseFloat(this.longitude) : 0.0;
    fields[DISTRICT_FIELD.fieldApiName] = this.district || 'Unknown';
    fields[CONFIRMED_FIELD.fieldApiName] = this.isChecked;
    fields[LeadSource_FIELD.fieldApiName] = 'Other';
    fields[MobilePhone_FIELD.fieldApiName] = '010-0000-0000';

    createRecord({ apiName: LEAD_OBJECT.objectApiName, fields })
        .then((lead) => {
            this.dispatchEvent(new ShowToastEvent({
                title: 'Success',
                message: `Lead 생성 완료 (ID: ${lead.id})`,
                variant: 'success'
            }));
        })
        .catch(error => {
            console.error('❌ Lead 생성 실패:', JSON.stringify(error, null, 2));
            let errorMessage = 'Unknown error occurred';
            if (error.body && error.body.message) {
                errorMessage = error.body.message;
            } else if (error.body && error.body.output && error.body.output.errors) {
                errorMessage = error.body.output.errors.map(err => err.message).join(', ');
            }
            this.dispatchEvent(new ShowToastEvent({
                title: 'Error',
                message: `Lead 생성 실패: ${errorMessage}`,
                variant: 'error'
            }));
        });
}
```

---

**3. LeadMapHome Component**

**Purpose:**

Displays Lead and Installed Store locations on a map with district boundaries and supports filtering.

**Key API Integrations**

•	**Apex Methods for Data Retrieval:**

•	getLeadLocations (wired) for Lead data.

•	getInstalledStoreLocations for installed store data.

•	**GeoJSON Integration:**

Loads district boundaries from a GeoJSON file via a static resource.

•	**Static Resource Loader:**

Loads Leaflet.js.

•	**User Feedback – Toast Notifications:**

Notifies users if data fails to load.

**Important Code Segments**

**Wire Service for Retrieving Lead Locations**

```
@wire(getLeadLocations)
wiredLeads({ error, data }) {
    if (data) {
        this.leads = data;
        if (this.isLeafletLoaded && this.map && this.selectedFilters.length > 0) {
            this.addMarkers();
        }
    } else if (error) {
        console.error('❌ 리드 데이터 로드 실패:', error);
        this.dispatchEvent(new ShowToastEvent({
            title: 'Error',
            message: '리드 데이터를 불러올 수 없습니다.',
            variant: 'error'
        }));
    }
}
```

**Load GeoJSON District Boundaries and Add to Map**

```
loadDistrictBoundaries() {
    fetch(GEOJSON_DISTRICTS)
        .then(response => response.json())
        .then(geojsonData => {
            const boundaryStyle = {
                color: 'Orange',
                weight: 2,
                fillOpacity: 0
            };
            L.geoJson(geojsonData, {
                style: boundaryStyle,
                onEachFeature: (feature, layer) => {
                    if (feature.properties && feature.properties.SIG_KOR_NM) {
                        layer.bindTooltip(feature.properties.SIG_KOR_NM, {
                            permanent: true,
                            direction: 'center',
                            className: 'district-label'
                        });
                    }
                }
            }).addTo(this.map);
        })
        .catch(error => {
            console.error('❌ GeoJSON 경계 로드 실패:', error);
        });
}
```

**Add Markers Based on Filters**

```
addMarkers() {
    // Remove existing markers
    if (this.markers && this.markers.length > 0) {
        this.markers.forEach(marker => marker.remove());
    }
    this.markers = [];

    // Add markers for each lead based on filter conditions
    this.leads.forEach(lead => {
        const lat = parseFloat(lead.Latitude__c);
        const lng = parseFloat(lead.Longitude__c);
        if (isNaN(lat) || isNaN(lng)) return;
        let shouldAdd = false;
        let chosenIcon = null;
        // Determine marker settings based on filters (example logic)
        if (this.selectedFilters.includes('타사제품이용') && lead.TableOrder__c === true) {
            shouldAdd = true;
            chosenIcon = 'https://maps.google.com/mapfiles/ms/icons/red-dot.png';
        }
        // (Additional filter conditions for '우선순위 낮음', '우선순위 중간', '우선순위 높음' can be applied here)
        if (shouldAdd && chosenIcon) {
            let customIcon = L.icon({
                iconUrl: chosenIcon,
                iconSize: [32, 32],
                iconAnchor: [16, 32],
                popupAnchor: [0, -32]
            });
            const detailUrl = `https://<your-domain>/lightning/r/Lead/${lead.Id}/view`;
            let marker = L.marker([lat, lng], { icon: customIcon })
                .addTo(this.map)
                .bindPopup(`<b>${lead.Name}</b><br>${lead.Address__c}<br><a href="${detailUrl}" target="_self" class="popup-btn">상세보기</a>`);
            this.markers.push(marker);
        }
    });

    // Add markers for installed stores if the filter is active
    if (this.selectedFilters.includes('설치된 매장')) {
        let blueIcon = L.icon({
            iconUrl: 'https://maps.google.com/mapfiles/ms/icons/blue-dot.png',
            iconSize: [32, 32],
            iconAnchor: [16, 32],
            popupAnchor: [0, -32]
        });
        this.installedStores.forEach(store => {
            const lat = parseFloat(store.Latitude__c);
            const lng = parseFloat(store.Longitude__c);
            if (isNaN(lat) || isNaN(lng)) return;
            let marker = L.marker([lat, lng], { icon: blueIcon })
                .addTo(this.map)
                .bindPopup(`<b>${store.Name}</b><br>${store.Address__c}`);
            this.markers.push(marker);
        });
    }
}
```

---

**4. TechApp Component**

**Purpose:**

Enables technicians to view and navigate to scheduled work locations by integrating map routing with Salesforce data.

**Key API Integrations**

•	**Apex Method – getWorksForDate:**

Retrieves scheduled work details for a specific date.

•	**Static Resource Loader:**

Loads Leaflet.js and Leaflet Routing Machine.

•	**Browser Geolocation API:**

Retrieves the technician’s current location.

•	**Leaflet Routing Machine:**

Calculates and displays a route from the technician’s current location to the work location.

•	**Lightning Navigation API:**

Navigates to detailed record pages.

**Important Code Segments**

**Load Map Libraries and Initialize Map**

```
renderedCallback() {
    if (this.leafletInitialized) {
        return;
    }
    this.leafletInitialized = true;
    Promise.all([
        loadStyle(this, LEAFLET_ZIP + '/leaflet.css'),
        loadScript(this, LEAFLET_ZIP + '/leaflet.js'),
        loadStyle(this, LEAFLET_ROUTING_ZIP + '/leaflet-routing-machine-3.2.12/dist/leaflet-routing-machine.css'),
        loadScript(this, LEAFLET_ROUTING_ZIP + '/leaflet-routing-machine-3.2.12/dist/leaflet-routing-machine.js')
    ])
    .then(() => {
        this.initializeMap();
        this.getUserLocation();
        if (this.selectedDate) {
            this.handleDateChange({ target: { value: this.selectedDate } });
        }
    })
    .catch(error => {
        console.error('Error loading Leaflet or Routing Machine:', error);
    });
}
```

**Retrieve Scheduled Works via Apex**

```
handleDateChange(event) {
    this.selectedDate = event.target.value;
    if (this.selectedDate) {
        getWorksForDate({ selectedDate: this.selectedDate })
            .then(result => {
                let worksWithDate = result.map(work => {
                    let newWork = { ...work };
                    newWork.formattedDate = work.Scheduled_Date__c
                        ? new Date(work.Scheduled_Date__c).toLocaleString()
                        : '';
                    return newWork;
                });
                this.works = worksWithDate;
                this.updateMapMarkers();
                this.drawRoute();
            })
            .catch(error => {
                console.error('Error fetching works:', error);
            });
    }
}
```

**Draw Route Using Leaflet Routing Machine**

```
drawRoute() {
    if (!this.locationFetched) {
        setTimeout(() => { this.drawRoute(); }, 1000);
        return;
    }
    if (this.routeControl) {
        this.map.removeControl(this.routeControl);
        this.routeControl = null;
    }
    if (!this.userLat || !this.userLng || !this.works || this.works.length === 0) {
        return;
    }
    let firstWork = this.works[0];
    if (!firstWork.Latitude__c || !firstWork.Longitude__c) {
        return;
    }
    this.routeControl = L.Routing.control({
        waypoints: [
            L.latLng(this.userLat, this.userLng),
            L.latLng(firstWork.Latitude__c, firstWork.Longitude__c)
        ],
        routeWhileDragging: false,
        showAlternatives: false,
        collapsible: true,
        createMarker: (i, wp) => {
            if (i === 0) {
                return L.marker(wp.latLng, {
                    icon: L.icon({
                        iconUrl: 'https://maps.google.com/mapfiles/ms/icons/red-dot.png',
                        iconSize: [32, 32],
                        iconAnchor: [16, 32]
                    })
                });
            }
            return L.marker(wp.latLng);
        }
    }).addTo(this.map);
}
```

**Open Navigation in Kakao Map**

```
openKakaoMapFirstWork() {
    if (!this.userLat || !this.userLng || !this.works || this.works.length === 0) {
        return;
    }
    const firstWork = this.works[0];
    if (!firstWork.Latitude__c || !firstWork.Longitude__c) {
        return;
    }
    const url = `https://map.kakao.com/link/from/내위치,${this.userLat},${this.userLng}/to/${firstWork.Name},${firstWork.Latitude__c},${firstWork.Longitude__c}`;
    window.open(url, '_blank');
}
```

**Navigate to Work Record Detail**

```
handleViewDetail(event) {
    const workId = event.currentTarget.dataset.id;
    this[NavigationMixin.Navigate]({
        type: 'standard__recordPage',
        attributes: {
            recordId: workId,
            objectApiName: 'Work__c',
            actionName: 'view'
        }
    });
}
```

---

**Common API Patterns Across Components**

•	**Toast Notifications:**

All components use ShowToastEvent to provide real-time user feedback.

•	**Dynamic Script and Style Loading:**

loadScript and loadStyle are consistently used to load external libraries such as Leaflet.js and the Leaflet Routing Machine from static resources.

•	**Apex Integration:**

Components interact with Salesforce data through Apex methods (e.g., updateLeadRecord, getWorksForDate, getLeadLocations, getInstalledStoreLocations) and Lightning Data Service (e.g., getRecord, createRecord).

•	**External Mapping Services:**

Integration with the Nominatim API (for geocoding and reverse geocoding) and GeoJSON data for displaying geographic boundaries.

---

This documentation outlines the key API interactions and includes the essential code segments from each component. For full implementation details, please refer to the complete source code.

```

```