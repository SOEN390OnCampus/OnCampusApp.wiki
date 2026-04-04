This page presents end-to-end tests for each user story, showcased as GIFs and linked to their corresponding Acceptance Test issues (AT-#), where the Product Owner reviews and approves or rejects them.

## Table of Contents

- [US-1.3 – Campus Switching](#us-13-campus-switching)
- [US-1.5 – Show additional informations for each building](#us-15-show-additional-information-for-each-building)
- [US-2.2 - Be able to have the building I am currently located as the start](#us-22-be-able-to-have-the-building-i-am-currently-located-as-the-start)
- [US-2.5 – Show additional informations for each building](#us-25-outdoor-direction-support-different-transportation-method)
- [US-2.6 – Support for the Concordia Shuttle Service](#us-26-support-for-the-concordia-shuttle-service)
- [US-3.1 - Connect to my Google Calendar](#us-31-connect-to-my-google-calendar)
- [US-3.2 - Select among multiple calendars](#us-32-select-among-multiple-calendars)
- [US-3.3 - Get a notification and an alert for classes that are about to start](#us-33-get-a-notification-and-an-alert-for-classes-that-are-about-to-start)
- [US-3.4 - Generate directions to class from pop-up notification](#us-34-generate-directions-to-class-from-a-pop-up-notification)
- [US-4.1 - Be able to locate rooms start or destination points in the Indoor maps for a specific Floor](#us-41-be-able-to-locate-rooms-start-or-destination-points-in-the-indoor-maps-for-a-specific-floor)
- [US-4.2 - Show the shortest path directions from specific location to chosen location](#us-42-show-the-shortest-path-directions-from-specific-location-to-chosen-location)
- [US-4.3 - Show the shortest path directions accessible directions for disabilities](#us-43-show-the-shortest-path-directions-from-specific-location-to-chosen-locationdisability-option-enabled)
- [US-4.4 - Highlight indoor points of interest (washrooms, water fountains, stairs, elevators)](#us-41-be-able-to-locate-rooms-start-or-destination-points-in-the-indoor-maps-for-a-specific-floor)
- [US-4.5 - Be able to show directions between rooms in different floors](#us-45-be-able-to-show-directions-between-rooms-in-different-floors)
- [US-4.6: Be able to show directions between rooms in different buildings](#us-46-be-able-to-show-directions-between-rooms-in-different-buildings)
- [US-5.1 - Show the nearest X outdoor points of interest](#us-51-show-the-nearest-x-outdoor-points-of-interest)
- [US-5.2 - Directions to selected outdoor POI](#us-52-directions-to-selected-outdoor-poi)

## US-1.3: (Campus Switching)
- Description: Verifies that the campus toggle button correctly updates its text and moves the map camera between SGW and Loyola coordinates.
- Note: covers US-1.1 and US-1.2 with it.
- links to [AT-1.1](https://github.com/SOEN390OnCampus/OnCampusApp/issues/45), [AT-1.2](https://github.com/SOEN390OnCampus/OnCampusApp/issues/46) and [AT-1.3](https://github.com/SOEN390OnCampus/OnCampusApp/issues/47)

![US-1.3 Demo](https://github.com/user-attachments/assets/bcade9cc-d3ce-4c8f-9680-6b2a3b6a2a66)

## US-1.5: (Show additional information for each building)
- Description: Verifies that Concordia buildings has a detail button that when clicked on will display a pop-up with additional information of that building.
- links to [AT-1.5](https://github.com/SOEN390OnCampus/OnCampusApp/issues/53)

![US-1.5 Demo](https://github.com/user-attachments/assets/1c921e8f-fdca-46f6-8931-e3c8b73465bb)

## US-2.1: (Be able to have the building I am currently located as the start)
- Description: Select a start and destination addresse either by searching or by clicking on the campus building
- links to [AT-2.1](https://github.com/SOEN390OnCampus/OnCampusApp/issues/54)

![US-2.1 Demo](gifs/US-2.1.gif)

## US-2.2: (Be able to have the building I am currently located as the start)
- Description: Verifies that the building I'm currently located in automatically sets as the starting destination when opening the search bar.
- links to [AT-2.2](https://github.com/SOEN390OnCampus/OnCampusApp/issues/55)

![US-2.2 Demo](https://github.com/user-attachments/assets/375f9c50-4aea-467b-9213-b2b7127db1d4)

## US-2.5: (Outdoor direction support different transportation method)
- Description: Verifies that direction searching support routes for walking, driving, and public transit
- Note: Covers US-2.3 and US-2.4 with it.
- links to [AT-2.5](https://github.com/SOEN390OnCampus/OnCampusApp/issues/58)

![US-2.5 Demo](https://github.com/user-attachments/assets/6d038fed-6622-48a1-871d-6a461f02e30b)

- Description: Verifies how direction searching handles wrong input and that it doesn't crash 

![US-2 3_to_2 5](https://github.com/user-attachments/assets/7be04b35-dbcf-4bea-8f05-ffde7302282c)

## US-2.6: (Support for the Concordia Shuttle Service)

- Description: Verifies that users can view and use the Concordia shuttle service when commuting between SGW and Loyola campuses.
![US-2.6 Demo](https://github.com/user-attachments/assets/c983897c-2a44-4de2-9d13-8b033557cd5a)

## US-3.1: (Connect to my Google Calendar)

- Description: Given the user has already authenticated with their Google Account and the user is on the Profile page when the user taps the "Sync Calendar" button then the app prompts the user to grant access to their Calendar and upon granting access, the app syncs the calendar data.
![US-3.1 Demo](https://github.com/user-attachments/assets/a2c76ac7-3b73-446f-8339-63d8a572f66f)

## US-3.2: (Select among multiple calendars)

- Description: The user should be able to select among multiple calendars from Google Calendar, so that he can keep track of schedules within the app
![US-3.2 Demo](gifs/US-3.2.gif)

## US-3.3: (Get a notification and an alert for classes that are about to start)

- Description: Verifies that the app successfully sends a pop-up notification to the phone right before a scheduled class starts.
![US-3.3 Demo Notification](https://github.com/user-attachments/assets/d30865ed-9a37-42bd-a95d-ae56be7f226f)

- Description: Verifies that a banner appears inside the app to show your next class details and a live countdown timer.
![US-3.3 Demo Alert](https://github.com/user-attachments/assets/fa032d20-d9b9-45b8-a3dd-1ba67ce4e79f)

## US-3.4: (Generate directions to class from a pop up notification)

- Description: Verifies that the app successfully generates directions from the building of the previous class to the building where the next classroom is located in from a pop-up notification to the phone.   
![US-3.4 Demo Directions from previous to next class](https://github.com/user-attachments/assets/012aa5cc-7bd4-4f3c-bf16-18e450ca0030)


## US-4.1: Be able to locate rooms (start or destination points) in the Indoor maps for a specific Floor 
- Description: Accesses the indoor map navigation page and searches for a specific room and adds a pin to it. Also contains points of interests (POIs) such as bathrooms, escalators, stairs, elevators and exit rooms.
- Note: Covers US-4.1 and 4.4

**Indoor Map Navigation page with POIs**
![us41 and 44](https://github.com/user-attachments/assets/d336db79-4398-4378-83b0-4e67dd557356)


**Search function**
![us41 v2](https://github.com/user-attachments/assets/91203c86-1f9b-43c3-811c-cc76f83f4784)


## US-4.2: Show the shortest path directions from specific location to chosen location
- Description: User selects start room. User selects destination room. User confirms. App calculates shortest path. Path is drawn on indoor map.

https://github.com/user-attachments/assets/f2bd84f4-e584-4f92-96d8-2a17988dca4c

## US-4.3: Show the shortest path directions from specific location to chosen location(Disability option enabled).
- Description: User enable disability option in the setting. User selects start room. User selects destination room. User confirms. App calculates shortest path. Path is drawn on indoor map and outdoor map.

![Screen_recording_20260402_211250-ezgif com-video-to-gif-converter](https://github.com/user-attachments/assets/f59a03ea-ffb2-4c99-bf1d-80576602c8e9)


## US-4.5: Be able to show directions between rooms in different floors
- Description: User selects room on Floor 2 and 5. App calculates path. Elevator/stairs are indicated. Route displays full multi-floor path.

https://github.com/user-attachments/assets/8065869e-97ff-4817-b7c0-2926709b9c31

## US-4.6: Be able to show directions between rooms in different buildings
- Description: User selects a room in Hall building as a starting point and then a room in LB building as a arriving point. App calculates path. Elevator/stairs are indicated. Route displays full cross-building path.

![ezgif-7a3ecf75c20b4102](https://github.com/user-attachments/assets/191f7800-7da5-4b0a-9c80-d916256fdee8)

## US-5.1: Show the nearest X outdoor points of interest
- Description: User selects a button on the main screen to display points of interest around campus based on categories (Restaurants, Bookstores and Shopping).

## US-5.2: Directions to selected outdoor POI
- Description: User selects a point of interest and generates directions to it based on their current location.

Same AT GIF for US 5.1 and 5.2:

![ezgif com-resize](https://github.com/user-attachments/assets/60aaf9ee-a498-48b4-be1a-544bfcc60e3c)



