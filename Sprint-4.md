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

# Eventual Connectivity Strategies

**1. Block functionality when offline:** Applied to "Add review" view (Mariana Díaz)

# Caching Strategies

**1. Cache falling back to network:** Cached network image to cache all images uses by default this cache strategy (Add review - Mariana Díaz)
**2. Cache but related to local storage:** Cache is stored of the comment the user is typing so he can return to it any time. (Add review - Mariana Díaz)

# Local Storage

**1. Shared Preferences:** When the user adds a new review, the review is saved in shared preferences since its personal information. (Add review - Mariana Díaz)

# Concurrency Strategies

**1. Async-Await:** The await is used to wait for the response of the API to store the review in the database. (Add review - Mariana Díaz)

# Micro Optimization Strategies

# Ethics Video

**Add video**

# Application Release

## Flutter

**Add release**

**!!!!The endpoint for the smart feature API is running in an AWS server that is shut down for the moment due to financial reasons, if tested is needed please contact m.diaza2@uniandes.edu.co**

# Tools Evidence

## Flutter Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/2

https://github.com/ISIS3510-202410-Team37/Flutter/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Flutter/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Flutter/milestones

## Backend Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/4

https://github.com/ISIS3510-202410-Team37/Backend/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Backend/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Backend/milestones

## Analytics Project

https://github.com/orgs/ISIS3510-202410-Team37/projects/5

https://github.com/ISIS3510-202410-Team37/Analytics/pulls?q=is%3Apr+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Analytics/issues?q=is%3Aissue+is%3Aclosed

https://github.com/ISIS3510-202410-Team37/Analytics/milestones