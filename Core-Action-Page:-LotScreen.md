### Core Action Page
**LotScreen**
_note: you must be on the develop-native branch to see all of this_

The render function in the LotScreen includes three VehicleSpaceLayers and one BuildingLayer amongst other components and views such as the search button.

The data used to populate the view is gathered in the `_loadLotView` function. That data includes the shapes of the buildings and parking spaces that exist on the Lot. Since a Lot doesn't change it's buildings or parking spaces frequently this data is stored in a global variable: GlobalVariables.LOT_DATA which is indexed into to retrieve the parking space shapes `this.state.parkingShaped`, buildings `this.state.lotShapes['buildings']`, and Lot `this.state.lotShapes['parking_lots'][0]["geo_info"]`.

```lotview.setState({
              centerCoordinate: lotview._calculateCenter(lot_coords),
              lotShapes: GlobalVariables.LOT_DATA,
              parkingShapes: lotParkingSpaceMap,
            });```