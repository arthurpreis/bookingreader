# Booking Reader

## OData 

The OData is provided through running an npm service that makes the tables available at `https://localhost:4004/odata/v4/travel/`. According to the metadata, 4 entity sets are available: Travels, Customers, Agencies and Bookings. In the list element, we use the following binding
```
items="{
  path: '/Bookings', 
  parameters: {
    $orderby: 'bookingNo asc',
    $expand: 'travel'
  }
}"
```
to list the elements present in the Booking set.
The `$expand: travel` line allows to link information that is present in the `/Travels` entity, using the `travel_ID` unique identifier.

## Filtering and sorting

Filtering and sorting is handled server-side. The `_applyServerQuery` passes queries through the URL. The function will populate an array with new parameters for the binding and pass them to a call of `changeParameters()`, which will refresh the binding and display the results with filtering and sorting applied.
All these parameters are concentrated in the `aFilters` array:
```
    const aFilters = [];
```
For example, in case there is a passenger name input:
```   
    ...
    const sPassenger = this.byId("passengerSearch")
                .getValue()
                .trim();
    ...
    if (sPassenger) {
        const sSafePassenger = sPassenger.replaceAll("'", "''");
        aFilters.push(
            "contains(passenger,'" + sSafePassenger + "')"
        );
    }
```
The text input to the `passengerSearch` field is cleaned and pushed into the array. The HTTP GET will include `$filter: contains(passenger, passenger name)` to query the server.
Later, this array is concatenated and passed as argument to the function call:
```
    const oListBinding = this.byId("bookingList")
                .getBinding("items");
    ... 
    oListBinding.changeParameters({
                "$filter": aFilters.length ? aFilters.join(" and ") : undefined,
            ...
            });
        }
```
The service type filter from the drop down menu is also pushed into the same array:
```
...
const sService = this.byId("serviceSelect").getSelectedKey();
...
if (sService !== "All") {
                aFilters.push("serviceType eq '" + sService + "'");
            }
...
```
To select the sorting order, we also get the value from the drop down menu and pass it into the `$orderby` parameter:
```
const sOrderBy = this.byId("sortSelect").getSelectedKey();
...
oListBinding.changeParameters({
                ...
                "$orderby": sOrderBy
            });
```
If the combination of filters return no matches, the list displays a default message: `noDataText="No matching bookings"`.
Each time the `_applyServerQuery` is called, the server receives a new `GET`, which can be seen in the terminal that is running the npm service. Example:
```
[odata] - > GET /Bookings {
  '$orderby': 'amount desc',
  '$expand': 'travel',
  '$select': 'ID,amount,bookingNo,currency,passenger,serviceType,status',
  '$filter': "serviceType eq 'Hotel' and contains(passenger,'Ana')",
  '$skip': '0',
  '$top': '6'
}
```