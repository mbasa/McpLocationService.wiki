
The following prompts can be used to illustrate how the `Geocoder` and `Routing` services can be called from within the Claude AI.


### Geocode Two Addresses then get the Driving Distance 

<img width="1114" alt="Screenshot 2025-06-05 at 17 06 22" src="https://github.com/user-attachments/assets/3e757a52-eab1-4cc8-9f6e-28a4b7600a13" />

**Prompt:**

```
get the Japanese addresses of Nihonbashi Takashimaya and Shinjuku Takashimaya then geocode the addresses. Display the full geocoded information and get the driving distance between the two coordinates.
```

### Reverse Geocode a Lat/Lng Coordinate 

<img width="1114" alt="Screenshot 2025-06-05 at 17 09 55" src="https://github.com/user-attachments/assets/c0a9e104-b170-4712-8edf-6cb90fb93914" />

***Prompt:***

```
reverse geocode this latitude/longitude coordinates  35.684647517, 139.703351633 and display the full output.
```

### Show the Shortest Path between Two Addresses

<img width="1042" alt="Screenshot 2025-06-05 at 22 59 30" src="https://github.com/user-attachments/assets/3989db0b-b86a-4684-a075-6a30def6fb86" />

***Prompt:***

```
get the address in Japanese of 杉並区立中央図書館, then geocode that address as well as this address 杉並区清水１−３−２. Use the coordinates of those geocoded addresses and get the shortest path between those two points. Finally, create a Leaflet map with OSM background and display the shortest path and the two points.  
```

### Show Drive Time Polygons with different Radiuses 

<img width="1042" alt="Screenshot 2025-06-05 at 23 08 26" src="https://github.com/user-attachments/assets/298e39e6-c791-49d2-a4cf-b3fe99faac89" />


***Prompt:***

```
get the Japanese address of the 杉並公会堂 and geocode the address. Use the geocoded coordinates to create a drive time polygon with 2000, 3000, 4000 meters radius. Then, create a Leaflet map with OSM as background data and display the geocoded point as well as  the different drive time polygons.
```

### Creating a Traveling Sales Person (TSP) Tour from a list of Addresses

<img width="1042" alt="Screenshot 2025-06-05 at 23 17 57" src="https://github.com/user-attachments/assets/2a227c91-9d17-47f9-8122-f8817484e5e1" />


<img width="1042" alt="Screenshot 2025-06-05 at 23 18 41" src="https://github.com/user-attachments/assets/11211f96-6d52-4e8a-ab65-ff65cba3e7d2" />

***Prompt:***

```
geocode the following addresses: 杉並区清水１−３−１４, 東京都杉並区荻窪5-20-7 吉田ビル　１Ｆ,東京都杉並区荻窪5-24-7 富士ビル　２Ｆ, 東京都杉並区高井戸東4-14-7,  東京都杉並区天沼3-10-16,  東京都杉並区上荻2-7-11. Get the geocoded coordinates and create a tour where the first address is the starting point and the other address have to be visited only once. The tour should end with the first address. Then, create a Leaflet map with OSM as background and display the different addresses as well  the tour lines. 
```

### Getting the 500m Mesh Census Data from a Point and a Walking Distance Radius ###

<img width="1056" alt="Screenshot 2025-06-24 at 11 52 00" src="https://github.com/user-attachments/assets/506ddb09-93eb-4bb8-a309-68fe548fbf21" />

***Prompt:***

```
using the address 東京都立川市曙町2-5-17 S&T ITOH BLD 4F, get the 15 minute walking distance census data and use the data to summarize and describe the area. 
```

### Creating a Site Usability Report based on the Walking/Driving Distance and the Census Data to Maximize AI's analytics. 

<img width="1100" alt="Screenshot 2025-06-25 at 11 25 08" src="https://github.com/user-attachments/assets/6cb33bdc-a77f-4840-8ffa-c6254d47c8d6" />

<img width="1100" alt="Screenshot 2025-06-25 at 11 23 06" src="https://github.com/user-attachments/assets/3c1216f1-15b3-4ce8-84b4-0bf4f9cd69a4" />


***Prompt:***

```
using this address 杉並区清水１−３−１, get the census data with a 700 meter radius. Analyze  the census data to determine if the address is suitable for a small standing-only bar.
```

### Creating a People Flow (人流) Statistical Report based on the Walking/Driving Distance and the People Flow Data based on mobile devices to Maximize AI's analytics. 

[Shinjuku-Halc.pdf](https://github.com/user-attachments/files/21340438/Shinjuku-Halc.pdf)


***Prompt:***

```
create a report in Japanese using People Flow data in a 2km walking distance area from Shinjuku West Exit Halc
```