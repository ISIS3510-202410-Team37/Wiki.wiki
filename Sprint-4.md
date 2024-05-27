# Value proposition

UniFood revolutionizes campus dining with its all-in-one app, offering a seamless and diverse culinary adventure tailored to individual preferences. Using advanced technology, UniFood provides personalized food recommendations based on dietary needs, past choices, and user preferences, ensuring every student finds their perfect meal without leaving campus. Beyond convenience, UniFood fosters community through shared experiences like group ordering, shared reviews, and food discovery challenges, all integrated with social platforms to encourage student engagement and interaction.

The app saves students time with its user-friendly interface, quick ordering, and efficient delivery options, whether ordering individually or as a group. UniFood also features an enticing loyalty program that rewards users with exclusive perks and discounts, encouraging continued engagement and enhancing user satisfaction. Seamlessly integrated into the campus ecosystem, UniFood transforms every meal into a communal and rewarding experience, where students can share, discover, and savor the best of local culinary delights together.

UniFood's revenue model includes commissions from partner restaurants, advertising fees, and premium features, ensuring sustainable growth while delivering a superior dining experience. With insights derived from user preferences, ordering behaviors, and engagement patterns, UniFood continuously enhances its offerings to provide a personalized, convenient, and community-driven dining solution for students.

# Micro optimization

## Initial state of the app

### Performance 

When the app launches:
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/958d72af-bb0b-4221-9048-3f98ad18256e)

As the app continues to execute 
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/6e8c4278-ce95-4204-b364-d438999f9129)

This allows us to understand that the launch of the app is much slower, then the spikes are rare in the performance of the app, so its an overall good performance.

### CPU Profiler

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/1fa3e931-6b29-4f60-8494-03f6e3929b23)

We can see there are some tasks that take a lot of CPU and a lot of time, approximately 150 seconds the one that took the longest.

### Memory

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/69d2a3ce-47a8-44a5-b08a-3ef8f7e68116)

Here we can see the overall usage of the app takes about 75 MB which was between the ranges we defined, however, it could still be optimized

## Micro-optimization 1: Insertion into the database in batches

These changes ensure that the insertion into the database is done in batches, reducing the overhead of multiple database transactions and improving performance.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/78ffbd5f-1faa-4d27-9533-47a0c7aeedf0)

When observing the new performance graph when the app launches we can see still some spikes but they are significantly reduced. This is also shown in the CPU profiler

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/5cd3f6ce-739b-40a2-a56d-104fa5f0fee8)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/ee142dc2-1cb9-4c00-83dc-12ecae33bbf0)

## Micro-optimization 2: Painting of the favorites view

Optimizing state management and reducing rebuilds target more efficient resource use and faster UI updates. Lazy loading with ListView.builder ensures that only visible items are rendered, saving memory. Improved error handling and connectivity checks provide a more robust and user-friendly interface, ensuring the app remains responsive and informative even in adverse conditions.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/1a1c87b9-06c5-43ab-9316-54a42fe049e3)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/511a302f-cb9c-4a94-beef-37b022b8111c)


The performance graph is visible to show that the performance spikes are lower when accesing this view

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/3a4dc563-0c9d-4dea-a286-1afbd7ab63e0)

The memory graph now shows there is a less memory usage as expected

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/2ef7804c-a5a0-4cce-80f6-3f257982e726)

## Micro-optimization 3: Search function and painting view

Debouncing the search input to prevent excessive state updates and rebuilds was added, caching the connectivity check to avoid unnecessary updates, extracting the FutureBuilder logic for better readability, and using ListView.builder for efficient rendering of the horizontal restaurant list. These changes target performance improvements, reducing CPU and memory usage, and enhancing the overall user experience by ensuring smoother interactions and faster responses.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/3e4508e1-6f95-4b86-878a-9b67082f2ba3)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/2a205a8e-4faf-4127-b00d-fddf4ed37d02)


We can observe how the performance has been reduced when using this view
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/93052ce4-efcb-4eef-ad7e-3f030970b5d0)

And there's also a significant change in the CPU graphs
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/b45b65f1-7730-4f33-8bd9-1f133f723f06)
 

## Micro-optimization 4: Restaurant repository cache and network enhancement

The _checkConnectivity method was streamlined to directly return a boolean value, simplifying the connectivity check process. Caching responses from network requests in the _cache map also helps in reducing redundant network calls and improves response times by serving cached data where applicable. These changes collectively contribute to a more efficient utilization of CPU resources, lower memory footprint, and faster response times by leveraging batch operations, optimized network request handling, and efficient data caching strategies.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/83091d2f-cbc5-4bb5-ad79-f761ac528403)

In the performance view is where the most change was observed since this is affecting directly the landing page, we can still see some spikes that are normal but there's definitely an improvement

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/cc4a9b0e-ae29-4896-942f-563ff92ab048)

And the CPU profiler was optimized as well

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78369609/7414a1b0-d4b3-4df0-a0cc-7e18bbef3935)

## Micro-optimization 5: Deleting unnecessary calls to set_state in login button

The micro-optimization involved consolidating multiple setState calls into a single call. Previously, setState was called several times to update different variables, causing unnecessary multiple widget rebuilds and increasing rendering load. By grouping state updates into a single setState call, the number of rebuilds is reduced, enhancing efficiency and performance by decreasing the load on Flutter's rendering engine.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78225654/e60e318f-6e8d-4bf5-af87-f283016f9c76)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78225654/1dd96e9a-bd6c-4604-be26-674f80329eda)

By consolidating multiple setState calls into a single call, the performance graph improves by showing reduced frame build times and lower CPU usage due to fewer widget rebuilds. This results in a more stable frame rate with fewer performance spikes, leading to a smoother and more responsive user experience. Consequently, the application becomes more efficient, with a noticeable reduction in rendering load and improved overall performance.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/78225654/916f394e-dff4-4832-b573-f5a15721d2b4)


## Micro-optimization 6: Reducing Object Creation Overhead in Repository Pattern for Improved Performance

The optimization involves creating instances of UserRepository and AnalyticsRepository once as final fields in the PreferencesRepository constructor, rather than instantiating them repeatedly within each method. This approach improves performance by:

**Reducing Object Creation Overhead:**

- Instantiating objects is computationally expensive. By creating UserRepository and AnalyticsRepository once, we avoid the cost of repeatedly constructing these objects.

**Enhancing Memory Usage:**

- Keeping a single instance of each repository reduces the memory footprint, as multiple instances of the same object do not need to be stored.

**Ensuring Consistency:**

- Reusing the same instance ensures that any state maintained within these repositories remains consistent across method calls, which can be particularly important for classes managing user sessions or logging.

This strategy is appropriate because it leverages the principles of object reuse and efficient memory management, which are critical in a performance-sensitive application such as a mobile app interacting with cloud services.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/66277226/53f4f0e3-3692-4b60-865e-c961869c64a3)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/66277226/6b0ec8ec-cfd0-4cde-8410-916112e88468)
![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/66277226/a242d2d2-8695-43b7-8fc9-3aa9284bba70)

Overall, the graph reflects these improvements by showing a more consistent and lower frame time, fewer jank frames, and an improved average FPS, indicating a smoother and more responsive application.

![image](https://github.com/ISIS3510-202410-Team37/Wiki/assets/66277226/9789ed01-85a9-4878-8b4b-9254fac0990b)


# Implemented BQs - Sprint 2

## Type 1: App Telemetry
- What are the main devices the app is being used in? Are they newer versions or older ones?  (Nicolás Maldonado)
- What is the current memory usage pattern of the app across different devices, and how does it vary based on user interactions and engagement levels?  (Mariana Díaz)

## Type 2: Direct user experience
- How far (in kilometers) is the user from the campus area? (David Rincón)

# Implemented BQs - Sprint 3

## Type 2: Direct user experience
- What are the most liked restaurants by users that a user can find nearby? (David Rincón)

## Type 3: New or deprecated/updated features
- What are the key features or functionalities that users are requesting the most, and how con we prioritize their development and implementation? (Mariana Díaz)

# Implemented BQs - Sprint 4

## Type 2: Direct user experience
- Which dishes fall into the user's desired price range that they can find nearby? (David Rincón)

## Type *: Combinations from 1 or 2 types
- What areas of the application do you observe a higher abandonment rate or lower feature utilization? (Mariana Díaz)

# Implemented Features

## Sprint 2

**1. Functionalities using phone´s sensors:** The restaurants shown have the distance between them and the user. The user is able to take a picture for his profile.

**2. Functionalities answering type 2 questions:** Show the distance between the campus and the user in his profile.

**3. Context Aware Functionality:** Filter just for nearby restaurants according to user´s location.

**4. Smart Feature:** Show recommended restaurants for the user based on his preferences.

**5. User Authentication functionality:** Authentication using email and password. (Sign up request name, email, password and password confirmation)

**6. Functionalities using external services:** Show the restaurant´s detail with all the information provided by the backend.

## Sprint 3

**7. Most liked restaurants:** Show the restaurant´s most liked that are near the user.

**8. Save user preferences and update suggestions:** Show the restaurant´s according to what is updated on settings

**9. See all restaurants:** The user can see a list of all the restaurants available in the app

**10. Distance from campus:** User can see the distance he is from campus on his profile

**11. See restaurant detail:** See all the details of the restaurants with more information than the one shown in the restaurants dashboard.

## Sprint 4

**12. Create a new review:** User can add a new review for the restaurant they choose.

**13. See all user's reviews:** The user can see all the reviews they have made to all restaurants

**14. Show plate detail:** Show the restaurant´s plate's detail with the ranking obtained

**15. See plates and reviews:** See plates and reviews in the restaurant detail

**16. Create a new reservation:**: User can create a reservation for a specific restaurant on the date and hour he wants.

**17. View and delete user's reservations:**: User can see his current reservations and delete them if he wants.

**18. Plates suggestions:**: User can see which plates are suggested by the app considering his budget and the restaurants nearby.

# Eventual Connectivity Strategies

**1. Block functionality when offline:** Applied to "Add review" view (Mariana Díaz)

**2. Show message when offline:** Applies to "My reviews" view (David Rincón)

**3. Block functionality when offline:** Applied to "Reservations" view (Nicolas Maldonado).

# Caching Strategies

**1. Cache falling back to network:** Cached network image to cache all images uses by default this cache strategy (Add review - Mariana Díaz)

**2. Cache but related to local storage:** Cache is stored of the comment the user is typing so he can return to it any time. (Add review - Mariana Díaz)

**3. Network falling back to cache:** Map structure to keep the recent plates shown before. (Favorites - David Rincón)

# Local Storage

**1. Shared Preferences:** When the user adds a new review, the review is saved in shared preferences since its personal information. (Add review - Mariana Díaz)

**2. Shared Preferences:** When the user loads his current reservations, these are saved in shared preferences so it doesn't have to be loaded again from the database. (Reservation - Nicolas Maldonado)

# Concurrency Strategies

**1. Async-Await:** The await is used to wait for the response of the API to store the review in the database. (Add review - Mariana Díaz)

**2. Stream:** The stream was used to wait for the reviews from the database. (My reviews - David Rincón)

**3. FutureBuilder:** The FutureBuilder was used for the _buildMakeReservationSection widget so the main thread isn't blocked while it loads (Reservation - Nicolas Maldonado)

# Ethics Video

https://uniandes-my.sharepoint.com/:v:/g/personal/m_diaza2_uniandes_edu_co/EbP7Rf2p0WxMmUrJxnudj0gBJsjrw4scjISzTsQNRPMk1w

# Application Release

## Flutter

https://github.com/ISIS3510-202410-Team37/Flutter/releases/tag/v3.0.0

**!!!!The endpoint for the smart feature API is running in an AWS server that is shut down for the moment due to financial reasons, if tested is needed please contact m.diaza2@uniandes.edu.co**

# Tools Evidence

## Flutter Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/2

https://github.com/ISIS3510-202410-Team37/Flutter/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Flutter/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Flutter/milestones?state=closed

## Backend Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/4

https://github.com/ISIS3510-202410-Team37/Backend/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Backend/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Backend/milestones?state=closed

## Analytics Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/5

https://github.com/ISIS3510-202410-Team37/Analytics/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Analytics/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Analytics/milestones?state=closed