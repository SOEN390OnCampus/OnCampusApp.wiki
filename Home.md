Welcome to the OnCampusApp wiki!


## Libraries and Frameworks

### Android SDK
The **Android SDK** serves as the primary development framework, as our team has extensive experience utilizing this IDE for building and testing mobile applications. While we have strong common background knowledge in Java, we have considered the transition to Kotlin or a hybrid approach to improve code safety and modern feature support. This native path ensures the high-precision positioning required for a campus environment, even though it requires careful management of the activity lifecycle to prevent performance degradation.

### Google Maps API
The **Google Maps API** is integrated to handle the spatial visualization of the campus layout and surrounding urban areas. Beyond basic map rendering, the API provides the essential infrastructure for interactive markers and informational overlays used to display building-specific data. A significant limitation is the API's lack of native indoor mapping; however, its robust support for custom tile overlays makes it the most viable foundation for the mapping layer of the O(n)Campus project.

### Google Directions API
The **Google Directions API** provides the underlying logic for calculating travel times and pathfinding between campuses. This service is vital for fulfilling the requirement of multi-modal transportation, allowing the app to toggle between walking and driving. A key challenge is that the API does not natively track the Concordia shuttle service, so our team will implement a layer of custom logic to bridge the gap between standard transit data and the university's proprietary shuttle schedule.

### Google Calendar API
The **Google Calendar API** is utilized to automate route generation based on the user's personal academic schedule. By identifying location metadata within upcoming events, the application can offer proactive navigation without manual entry. While this introduces a higher threshold for security compliance regarding user privacy, the improvement in user flow justifies the added architectural complexity.

### Google Firebase
**Google Firebase** is justified as our primary data solution to support real-time features and collaborative persistence. We require a database not just for static storage, but to handle dynamic user state such as saved favorite routes and user-specific calendar sync preferences that must persist across sessions. Since it runs through the cloud, Firebase makes our team collaboration seamless and ensures data remains accessible even when users switch devices.

### Spring Boot
**Spring Boot** acts as a supplementary backend layer to handle business logic that exceeds the capabilities of client-side functions. This hybrid approach allows for a clean separation of concerns, ensuring that heavy computations, such as custom route optimization or bridging external university APIs, are handled in a robust, testable environment. This ensures the application remains maintainable as the project scale increases.

### Testing Frameworks
Testing frameworks for this project will extend beyond our initial experience with **JUnit** and **Mockito**. While we use Mockito as a mocking framework to isolate components and test user inputs like button presses, we recognize that these tools do not cover full end-to-end (E2E) testing. To address this, we are researching frameworks like **Appium** and **Selendroid** to perform automated functional testing, ensuring the UI remains responsive and the integration between Google APIs and our backend is seamless.
