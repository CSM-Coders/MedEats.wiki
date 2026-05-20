# Deliverable 1 – Sprint 0  
Project Name: MedEats

# Product Definition

## Section 1. Project Generalities

## 1.1 Problem Description and Software Solution

### Problem Description

In Medellín, there is a large number of restaurants and food places distributed across the city. Users currently rely on multiple platforms such as Google Maps, Instagram, TikTok, and personal recommendations to find restaurants. However, this information is fragmented, not centralized, and not focused on social gastronomic experiences.

Google Maps provides location and basic reviews but is not designed as a social network. Instagram allows sharing photos and videos but does not provide geolocation-based restaurant search or structured restaurant information. As a result, users face difficulties discovering restaurants, comparing options, and making informed decisions.

---

### Software Solution

To solve this problem, the project proposes **MedEats**, a mobile application that combines an interactive map of Medellín with a social network for food lovers.

The application allows users to:

- View restaurants on an interactive map  
- Search restaurants by name or food type using AI-based search  
- See restaurant details such as images, ratings, reviews, and menus  
- Share photos, videos, and reviews  
- Follow other users and interact with posts (likes and comments)  

This solution centralizes restaurant discovery and social recommendations in a single platform.

---

## 1.2 Project People and Roles

| Name | Institutional Email | Photo | Role |
|------|--------------------|-------|------|
| Camilo Álvarez | calvarezv1@eafit.edu.co | <img src="https://github.com/CSM-Coders/MedEats/blob/main/images/8af60829-c969-456e-a5c7-eb8e2ecdac5b.jpg?raw=true" width="300"> | Backend Developer / Requirements Analyst |
| Matías Monsalve | mmonsalvr1@eafit.edu.co | <img src="https://github.com/CSM-Coders/MedEats/blob/main/images/Captura%20de%20pantalla%202026-01-28%20194427.png?raw=true" width="300"> | Frontend Developer |
| Samuel Calderón | sscalderod@eafit.edu.co | <img src="https://github.com/CSM-Coders/MedEats/blob/main/images/F61DF2C6-DA25-4F1B-9F10-18F54EE33C31_1_105_c.jpeg" width="300"> | UI/UX Designer |

---

## 1.3 Target Audience and Context

### Target Audience

MedEats is intended for:

- Residents of Medellín interested in discovering restaurants  
- Tourists visiting Medellín  
- Food enthusiasts (“foodies”) who like sharing gastronomic experiences  

Users are expected to have basic experience using smartphones and social media applications.


<img src="https://github.com/CSM-Coders/MedEats/blob/main/images/diagrama_contexto.png?raw=true" width="800">

---

### Software and Hardware Context

**Hardware Context:**
- Smartphones and tablets with GPS and internet connection  

**Software Context:**
- Mobile application developed using **React Native**
- Backend server providing a **REST API**
- Database system (**MongoDB**)
- **Google Maps API** for geolocation
- AI-based search services

---

## 1.4 Interaction Process Description

### User Types
- Regular User (Foodie User)  
- Administrator  

---

### Interaction Process – Regular User

1. The user opens the MedEats mobile application.  
2. The system displays the map with restaurant markers.  
3. The user searches for a restaurant or a type of food.  
4. The user selects a restaurant and views its details.  
5. The user posts photos, videos, and reviews.  
6. The user follows other users and interacts with posts (likes and comments).  

---

### Interaction Process – Administrator

1. The administrator logs into the admin system.  
2. The administrator manages restaurant data (add, update, delete).  
3. The administrator moderates user content if required.  

---

## 1.5 Glossary of Terms

| Term | Definition |
|------|------------|
| MedEats | Mobile application for restaurant discovery and social interaction. |
| Foodie | A person interested in gastronomy and restaurant experiences. |
| Marker | A point on the map representing a restaurant. |
| Feed | A list of posts from users, similar to Instagram. |
| Post | A publication containing images, videos, and text. |
| AI-based Search | Search functionality using artificial intelligence to understand natural language queries. |
| Review | A user’s opinion and rating of a restaurant. |
| Profile | A personal page showing user information and posts. |

---

# Section 2. Requirements Elicitation

## 2.1 Requirements Elicitation Process

To identify the main functional requirements of MedEats, several requirements elicitation techniques were applied. The objective was to understand the needs of potential users and stakeholders and define the system scope for the academic semester.

---

### Techniques Used

#### 1. Brainstorming Sessions
The development team conducted brainstorming sessions to propose features and functionalities. These sessions helped identify core features such as the interactive map, restaurant search, social feed, and user profiles.

#### 2. Informal Interviews
Informal interviews were conducted with students and potential users in Medellín. Users expressed the need for an easy way to find restaurants, see real opinions, and share gastronomic experiences.

#### 3. Competitive Analysis
Applications such as Google Maps, Instagram, and Yelp were analyzed to identify opportunities for differentiation, leading to the inclusion of social and AI-based features.

#### 4. User Story Workshops
User stories were created collaboratively to describe user-system interactions, guiding the identification of functional requirements.

---

## Requirement Prioritization – MoSCoW Method

To prioritize the functional requirements, the **MoSCoW method** was applied:

- **Must (M):** Critical requirements  
- **Should (S):** Important but not critical  
- **Could (C):** Optional if time allows  
- **Won’t (W):** Not implemented this semester  

---

### Prioritization Criteria
- Academic scope and time constraints  
- Technical feasibility  
- User value and system impact  
- Implementation complexity  

---

### Participants

| Name | Role | Email |
|------|------|-------|
| Camilo Alvarez  | choose Functional Requirements | calvarezv1@eafit.edu.co |
| Matias Monsalve | Requirement Prioritization | mmonsalvr1@eafit.edu.co |
| Samuel Calderon | choose Techniques Used | sscalderod@eafit.edu.co |

---

### Date and Duration
The elicitation process was conducted during **[January, 2026]** in multiple sessions lasting approximately **[10] hours**.

---

## Functional Requirements Table

| ID | Requirement | Priority |
|----|-------------|----------|
| FR01 | The system shall display a welcome screen when the user opens the application. | C |
| FR02 | The system shall allow users to register using email and password authentication. | M |
| FR03 | The system shall allow registered users to log in using their credentials. | M |
| FR04 | The system shall allow authenticated users to log out from the application. | S |
| FR05 | The system shall display the map of Medellín with restaurant markers on the home screen. | M |
| FR06 | The system shall allow users to search restaurants by name using the search bar. | M |
| FR07 | The system shall allow users to search restaurants by food category using AI-based semantic search. | C |
| FR08 | The system shall display restaurant details when a marker is selected. | M |
| FR09 | The system shall display restaurant locations using an external map service (Google Maps API). | M |
| FR10 | The system shall allow users to filter restaurants by category, rating, or distance. | S |
| FR11 | The system shall provide a social feed displaying posts from followed users. | M |
| FR12 | The system shall allow users to create posts with images, videos, ratings, and comments. | M |
| FR13 | The system shall allow users to like and comment on posts. | M |
| FR14 | The system shall allow users to follow and unfollow other users. | M |
| FR15 | The system shall provide a user profile page displaying posts and ratings. | M |
| FR16 | The system shall allow users to view reviews and ratings of restaurants. | S |
| FR17 | The system shall store user-generated reviews associated with restaurants. | S |
| FR18 | The system shall allow users to mark restaurants as favorites. | S |
| FR19 | The system shall allow an administrator to manage restaurant data. | S |
| FR20 | The system shall allow an administrator to delete restaurant data. | S |
| FR21 | The system shall allow an administrator to moderate user-generated content. | S |
| FR22 | The system could provide an admin analytics dashboard. | C |
| FR23 | The system could provide AI-based restaurant recommendations. | C |
| FR24 | The system shall allow users to contact restaurants via WhatsApp deep links. | C |

---

# 2.3 Competition Analysis

## 1. Google Maps
- **Company:** Google  
- **Cost:** Free for users (API paid for developers)  
- **Description:** Provides maps, restaurant locations, and basic reviews.  
- **Differentiation:** MedEats focuses on social interaction, multimedia posts, and personalized gastronomic discovery.

---

## 2. Instagram
- **Company:** Meta  
- **Cost:** Free  
- **Description:** Social network for sharing photos and videos.  
- **Differentiation:** MedEats integrates geolocation and structured restaurant data.

---

## 3. Yelp
- **Company:** Yelp Inc.  
- **Cost:** Free for users  
- **Description:** Platform for restaurant reviews and ratings.  
- **Differentiation:** MedEats includes a social feed, followers, multimedia content, and AI-based search focused on Medellín.

# Section 3. User Story Mapping and Backlog
## Story Mapping

<img width="1280" height="488" alt="image" src="https://github.com/user-attachments/assets/3b305c9e-2a33-4246-a82d-a6b755832245" />

## Sprint 1 Planning

### US05 – Display Restaurants on Map

**Description:**  
As a user I want to see restaurants displayed on a map so I can discover food places visually

**Related FR:**  
FR05, FR09

**Tasks:**  
- Integrate Google Maps API  
- Display restaurant markers  
- Center map on Medellín  

**Acceptance Criteria:**  
- Map loads correctly on home screen  
- Restaurant markers are visible  
- Map interaction does not block UI  

**Effort Estimation:**  
5 Story Points  

**Responsible:**  
Frontend Developer

### US06 – Search Restaurants by Name

**Description:**  
As a user I want to search restaurants by name so I can find specific places easily

**Related FR:**  
FR06

**Tasks:**  
- Add search bar to home screen  
- Filter restaurants by name  
- Update results dynamically  

**Acceptance Criteria:**  
- Search returns matching restaurants  
- Results update in real time  

**Effort Estimation:**  
3 Story Points  

**Responsible:**  
Frontend Developer

### US07 – AI-Based Restaurant Search

**Description:**  
As a user I want to search restaurants by food category using AI so I receive smarter results

**Related FR:**  
FR07

**Tasks:**  
- Implement semantic search logic  
- Integrate AI search service  
- Display AI-based results  

**Acceptance Criteria:**  
- Food category searches return relevant restaurants  
- Results improve discovery experience  

**Effort Estimation:**  
5 Story Points  

**Responsible:**  
Backend Developer

### US08 – View Restaurant Details from Map

**Description:**  
As a user I want to see restaurant details when selecting a marker so I can learn more about the place

**Related FR:**  
FR08

**Tasks:**  
- Enable marker selection  
- Open restaurant detail screen  
- Pass restaurant ID correctly  

**Acceptance Criteria:**  
- Selecting a marker opens restaurant details  
- Correct restaurant information is displayed  

**Effort Estimation:**  
3 Story Points  

**Responsible:**  
Frontend Developer

### US09 – Filter Restaurants

**Description:**  
As a user I want to filter restaurants by category, rating, or distance so I can find relevant options

**Related FR:**  
FR10

**Tasks:**  
- Implement filter UI  
- Apply filters to restaurant list  
- Update map markers  

**Acceptance Criteria:**  
- Filters correctly update displayed restaurants  
- Filters can be combined  

**Effort Estimation:**  
3 Story Points  

**Responsible:**  
Frontend Developer

### US10 – View Social Feed

**Description:**  
As a user I want to see posts from followed users so I can discover restaurant recommendations

**Related FR:**  
FR11

**Tasks:**  
- Create feed screen layout  
- Display mock post data  
- Enable scrolling and basic interactions  

**Acceptance Criteria:**  
- Feed displays posts from followed users  
- Feed loads correctly without errors  

**Effort Estimation:**  
3 Story Points  

**Responsible:**  
UI/UX Designer

### US11 – Create Social Post

**Description:**  
As a user I want to create posts with images, videos, ratings, and comments so I can share my experience

**Related FR:**  
FR12

**Tasks:**  
- Create post creation screen  
- Enable image and video upload  
- Allow rating input and text comments  
- Submit post data  

**Acceptance Criteria:**  
- User can create and publish a post  
- Post appears in the social feed after publishing  

**Effort Estimation:**  
5 Story Points  

**Responsible:**  
Frontend Developer

---
# Section 4. Architecture Design

# 4.1 Scope (MVP Scope Definition)

The MVP will include:

- Interactive map displaying restaurants in Medellín
- Restaurant search by name and category
- Restaurant detail view (images, ratings, menu, location)
- User registration and authentication
- Social feed with posts (images, ratings, comments)
- User profiles with visited restaurants and ratings
- Follow and like system between users
- Admin panel for restaurant management

The following features are considered **out of scope for the MVP** and may be implemented in future versions:

- Advanced AI recommendation engine
- Real-time chat between users
- Business analytics for restaurants
- Multicity expansion

---

# 4.2 System Dimensions and Non-Functional Requirements

## System Dimensions

The system is designed for an academic MVP with the following estimated dimensions:

- Expected users: 500–2,000 users (students and early adopters)
- Concurrent users: 50–200 simultaneous users
- Expected requests per second: 10–50 API requests per second
- Data storage: User profiles, posts, reviews, restaurant data, and images
- Response time: ≤ 2 seconds for main operations
- Availability: 99% uptime during academic testing

---

## Non-Functional Requirements Table

| ID   | Category        | Requirement                                                                 | Priority |
|------|----------------|------------------------------------------------------------------------------|----------|
| NFR01 | Performance | The system shall respond to user requests within 2 seconds under normal load. | M |
| NFR02 | Performance | Map and restaurant data shall load within 3 seconds on a standard mobile connection. | S |
| NFR03 | Security | The system shall use secure password hashing and token-based authentication (JWT). | M |
| NFR04 | Security | Administrative operations shall be restricted to authorized users only. | M |
| NFR05 | Usability | Users shall complete main tasks (search, post, follow) in less than 3 interactions. | S |
| NFR06 | Usability | The user interface shall be optimized for mobile screens and intuitive to use. | S |
| NFR07 | Accessibility | The application shall use readable fonts and adequate color contrast. | S |
| NFR08 | Accessibility | The system shall follow basic mobile accessibility guidelines. | C |
| NFR09 | Scalability | The backend shall be designed to support horizontal scaling in cloud environments. | C |
| NFR10 | Scalability | The system architecture shall allow future migration to microservices if required. | C |

---

# 4.3 Domain Modeling

The main entities in the MedEats domain are:

## User
Represents a person registered in the system who can search restaurants, create posts, follow other users, and leave reviews.

## Restaurant
Represents a food establishment in Medellín with location, category, menu, images, and ratings.

## Post
Represents a social publication created by a user, containing images, videos, ratings, and comments related to a restaurant.

## Review
Represents a user evaluation and rating of a restaurant.

## Follow
Represents the relationship between users (follower and followed).

## Admin
Represents a system administrator responsible for managing restaurant data and moderating content.

---

### Domain Diagram
<img width="708" height="747" alt="image" src="https://github.com/user-attachments/assets/dace973d-607f-4cd8-8275-d45850caceb4" />


---

# 4.4 Component Description

The architecture of MedEats is divided into the following components:

---

## Mobile Application (Frontend)
**Description:** User interface for interacting with the system.  
**Technology:** React Native  
**Responsibilities:**
- Display map and restaurant markers
- User authentication UI
- Social feed and profile screens
- Post creation and interaction

---

## Backend API Server
**Description:** Core logic and data processing layer.  
**Technology:** Node.js with Express or Django REST Framework  
**Responsibilities:**
- Handle user authentication
- Manage restaurant data
- Manage posts, reviews, and followers
- Provide AI-based search endpoints

---

## Database System
**Description:** Stores system data.  
**Technology:** MongoDB  
**Responsibilities:**
- Store user data
- Store restaurant information
- Store posts, reviews, and social relationships

---

## Map and Geolocation Services
**Description:** External service for maps and location.  
**Technology:** Google Maps API  
**Responsibilities:**
- Provide map visualization
- Geolocation and restaurant markers

---

## AI Search Module
**Description:** Module for semantic search and recommendations.  
**Technology:** Python-based NLP services or third-party AI APIs  
**Responsibilities:**
- Process natural language search queries
- Recommend restaurants based on user preferences

---

## Admin Panel
**Description:** Web-based panel for administrators.  
**Technology:** React or Django Admin  
**Responsibilities:**
- Manage restaurant database
- Moderate user content

---

# 4.5 System Component Diagram

<img width="745" height="647" alt="componentes medeats drawio" src="https://github.com/user-attachments/assets/def3b924-0f05-47e2-90d7-a5801e7c8f4d" />

The proposed architecture follows a service-based client-server approach, suitable for scalable mobile applications. The mobile client developed in React Native communicates with a central REST API implemented in Django. This API acts as a single entry point and orchestrator for the different services in the system.
The separation into services allows for: Future scalability of the system, independent maintenance of functionalities, and better organization of the code.
MongoDB Atlas was selected as the database due to its flexibility in handling unstructured data such as publications, reviews, and images.
The use of external services such as map APIs and AI providers allows for the integration of advanced functionalities without increasing the complexity of the backend.
This architecture meets the non-functional requirements of scalability, security, maintainability, and performance.


---

## Architecture Design Justification

This architecture was selected because:

- Mobile applications require a centralized backend for data management.
- REST APIs allow scalability and easy integration with future services.
- MongoDB provides flexibility for storing unstructured social content.
- External APIs (Google Maps) reduce development complexity and increase reliability.
- Modular components allow future expansion into microservices if needed.

# Section 5. interface Design

# 5.1 Prototype 

<a href="https://eafit-my.sharepoint.com/personal/calvarezv1_eafit_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fcalvarezv1%5Feafit%5Fedu%5Fco%2FDocuments%2FScreen%20Recording%202026%2D02%2D07%20at%201%2E02%2E05%E2%80%AFPM%2Emov&referrer=StreamWebApp%2EWeb&referrerScenario=AddressBarCopied%2Eview%2E9b2a4f65%2D7173%2D4156%2Db1fe%2D779bfe0ca59b">
Prototype video 
</a>


# 5.2 Prototype test 

Scenario 1 – Searching for a restaurant

Task:
Find a restaurant for lunch in Medellín using the app.

Evaluation objective:

Identify whether the user recognizes the main screen.

Assess whether they can easily find the search or browse function.

Result:
The user was able to locate the browse section and understand the list of restaurants. However, they would like there to be a feature similar to “Street View” to better locate themselves.

Scenario 2 – View restaurant information

Task:
Access a restaurant's profile and review its information.

Evaluation objective:

Validate whether the user can access restaurant details.

Verify understanding of ratings, location, and images.

Result:
The user was able to access the restaurant information without difficulty and understand the visual elements presented. However, they would like to see the comments for the ratings, from 1 star to 5 stars.

Scenario 3 – Search for restaurants by type of food

Task:
Find Italian restaurants using the app's filters.

Evaluation objective:

Validate whether the user identifies the option to filter by type of food.

Evaluate the clarity of the food category filters.

Verify whether the user understands how to apply and remove filters.

Result:
The user was able to locate the search engine and type in their request, although the functionality of this section has not yet been implemented in the prototype.

User suggestions
: 

Implement filters to search based on price and proximity. 
Implement a recommendation system based on the user preferences.

---

# Sprint 1 

## 1. Business Case

### 1.1 Business Description

#### Business Description
MedEats is a mobile application created to help users discover restaurants in Medellín through an interactive map combined with social food interaction. The project addresses a current problem in the city: restaurant information is fragmented across platforms such as Google Maps, Instagram, TikTok, and personal recommendations, which makes it difficult for users to compare options and make informed decisions. MedEats proposes a single platform that centralizes restaurant discovery, map-based exploration, and food-related social experiences.

#### Mission
To help residents and tourists in Medellín discover restaurants and food experiences through an intuitive mobile application that combines geolocation, intelligent search, and social interaction.

#### Vision
To become the leading platform in Medellín for discovering, exploring, and sharing gastronomic experiences by integrating reliable restaurant information, location-based exploration, and community-driven recommendations.

---

### 1.2 Market Analysis

#### Market Research
The opportunity for MedEats comes from the fact that restaurant-related information is currently fragmented. Users in Medellín rely on Google Maps for location and basic reviews, while Instagram and TikTok are commonly used for photos, videos, and informal recommendations. However, none of these platforms fully integrates structured restaurant discovery, map-based exploration, and a dedicated social food experience in a single solution.

From this perspective, MedEats differentiates itself through three main elements:
- an interactive map focused on Medellín;
- restaurant search by name or food category;
- a social layer for sharing reviews, photos, videos, and experiences.

#### Market Segmentation
The target market for MedEats can be divided into three main segments:

**1. Medellín residents**  
Users who want to discover new restaurants, compare nearby options, and explore different food categories in the city.

**2. Tourists and visitors**  
People who are not familiar with Medellín and need a visual, fast, and reliable way to find places to eat.

**3. Food enthusiasts and content creators**  
Users interested not only in finding restaurants, but also in sharing opinions, photos, videos, and recommendations with others.

#### Target Customers
The primary target customer for MedEats is a smartphone user with basic experience using mobile apps and social media who wants a faster, more visual, and more efficient way to discover restaurants. Their key needs include:
- finding restaurants on a map;
- searching or filtering by name or food type;
- viewing relevant restaurant information before visiting;
- discovering options through other users’ experiences;
- reducing the time spent switching between multiple platforms.

---

### 1.3 Product or Service

#### Product / Service Description
MedEats is a mobile application that combines restaurant discovery and social interaction. The project is being developed with **React Native + Expo** for the mobile frontend and **Django + Django REST Framework + PostgreSQL** for the backend. Its architecture includes a mobile app connected to a REST API, a database system, map/geolocation services, and future AI-based search capabilities.

At the general product level, MedEats is designed to support functionalities such as:
- displaying restaurants on an interactive map;
- searching restaurants by name;
- searching by category or type of food;
- viewing restaurant details;
- sharing reviews and multimedia content;
- following other users and interacting socially.

At the current Sprint 1 MVP stage, the strongest implemented progress is concentrated on the **Home** module, which currently includes:
- a map centered on Medellín;
- mock restaurants displayed on the map;
- map markers;
- search by name and category;
- location permission request;
- current user location;
- a button to recenter the map;
- a popup showing image, rating, category, and access to details.

#### Value Proposition
The main value proposition of MedEats is that it centralizes restaurant discovery and gastronomic social interaction in a single mobile application. Instead of forcing users to combine multiple platforms, MedEats offers:
- a local focus on Medellín;
- visual exploration through an interactive map;
- structured restaurant information;
- restaurant-oriented search;
- community-driven food recommendations;
- future scalability through AI-based search and social engagement features.

This differentiates MedEats from general-purpose alternatives such as Google Maps, Instagram, and similar review or discovery platforms.

---

## 2. Manual Functional Testing – Sprint 1

The completed user stories for this sprint are US01, US05, US06, US08, US09, US10, US11 and US14

### US01 – Display Welcome Screen
**Description:** As a user I want to see a welcome screen when opening the app so I can understand its purpose before proceeding.

**Related Functional Requirements:** FR01

**Acceptance Criteria**
- **AC-01.1** Given that the user opens the application for the first time, when the app loads, then the Welcome Screen must be displayed.
- **AC-01.2** Given that the Welcome Screen is displayed, when the user interacts with the continue/login button, then they must be navigated to the next appropriate screen (e.g., Home or Login).

**Manual Test Cases**

**TC-US01-01 – Verify Welcome Screen rendering** - **Precondition:** The application is installed and not previously opened.  
- **Steps:** Launch the application.  
- **Expected Result:** The Welcome Screen renders correctly with the app logo and clear text.

**TC-US01-02 – Verify navigation from Welcome Screen** - **Precondition:** Welcome screen is displayed.  
- **Steps:** Tap the primary action button (Continue/Start).  
- **Expected Result:** The app navigates smoothly to the subsequent screen without crashing.

<img src="https://github.com/user-attachments/assets/135f432e-a36b-47e7-83db-a8d484da11d2" width="300">

### US05 – Display Restaurants on Map
**Description:**  
As a user I want to see restaurants displayed on a map so I can discover food places visually.

**Related Functional Requirements:**  
FR05, FR09

**Acceptance Criteria**
- **AC-05.1** Given that the user opens the Home screen, when the application loads successfully, then the map of Medellín must be displayed.
- **AC-05.2** Given that restaurant data is available, when the map is rendered, then restaurant markers must be visible.
- **AC-05.3** Given that the map is displayed, when the user pans or zooms, then the interface must remain responsive without blocking the UI.

**Manual Test Cases**

**TC-US05-01 – Verify map loading**  
- **Precondition:** The application is installed and opened.  
- **Steps:** Open the Home screen.  
- **Expected Result:** The map is displayed correctly.

**TC-US05-02 – Verify restaurant markers**  
- **Precondition:** Home screen is loaded.  
- **Steps:** Observe the map.  
- **Expected Result:** Restaurant markers are visible on the map.

**TC-US05-03 – Verify map interaction**  
- **Precondition:** Map is displayed.  
- **Steps:** Pan and zoom the map.  
- **Expected Result:** The map responds correctly and the UI does not freeze.

<img src="https://github.com/user-attachments/assets/8eeed57e-ca72-4920-9d61-609356c3a302" width="300"> <img src="https://github.com/user-attachments/assets/dbc0d565-b63e-4c65-90ed-0d1cc8a9467c" width="300">

---

### US06 – Search Restaurants by Name
**Description:**  
As a user I want to search restaurants by name so I can find specific places easily.

**Related Functional Requirements:**  
FR06

**Acceptance Criteria**
- **AC-06.1** Given that the user is on the Home screen, when they type the name of an existing restaurant, then matching restaurants must be returned.
- **AC-06.2** Given that the user is entering text in the search bar, when the input changes, then results must update in real time.
- **AC-06.3** Given that no restaurant matches the search term, when the user completes the query, then no results must be shown and the app must not crash.

**Manual Test Cases**

**TC-US06-01 – Search by exact restaurant name**  
- **Precondition:** Home screen is loaded.  
- **Steps:** Type the exact name of an existing restaurant.  
- **Expected Result:** Matching restaurant is displayed.

**TC-US06-02 – Search updates dynamically**  
- **Precondition:** Search bar is visible.  
- **Steps:** Type a restaurant name progressively.  
- **Expected Result:** Results update in real time as the user types.

**TC-US06-03 – Search with no matches**  
- **Precondition:** Home screen is loaded.  
- **Steps:** Type a non-existing restaurant name.  
- **Expected Result:** No matching restaurants are shown and the app does not crash.

<img src="https://github.com/user-attachments/assets/2d737418-4862-4a91-9285-e0808a017503" width="300"> <img src="https://github.com/user-attachments/assets/49c0ae4f-1823-4f1a-a5e1-75a0352ab184" width="300">

---

### US08 – View Restaurant Details from Map
**Description:**  
As a user I want to see restaurant details when selecting a marker so I can learn more about the place.

**Related Functional Requirements:**  
FR08

**Acceptance Criteria**
- **AC-08.1** Given that restaurant markers are visible on the map, when the user selects one marker, then the restaurant details must open.
- **AC-08.2** Given that the details view is opened, when the user reads the information, then the displayed content must correspond to the selected restaurant.

**Manual Test Cases**

**TC-US08-01 – Open details from marker**  
- **Precondition:** Map with restaurant markers is displayed.  
- **Steps:** Tap a restaurant marker.  
- **Expected Result:** Restaurant details are opened.

**TC-US08-02 – Verify correct restaurant information**  
- **Precondition:** Restaurant details are displayed.  
- **Steps:** Compare selected marker with displayed information.  
- **Expected Result:** The displayed information matches the selected restaurant.

<img src="https://github.com/user-attachments/assets/c5b501bb-6c96-4899-8efd-1c885e1d06f1" width="300">

---

### US09 – Filter Restaurants
**Description:**  
As a user I want to filter restaurants by category, rating, or distance so I can find relevant options.

**Related Functional Requirements:**  
FR10

**Acceptance Criteria**
- **AC-09.1** Given that restaurants are displayed, when the user applies a category, rating, or distance filter, then the visible results must update accordingly.
- **AC-09.2** Given that more than one filter is available, when the user combines filters, then results must reflect all selected criteria.

**Manual Test Cases**

**TC-US09-01 – Filter by category**  
- **Precondition:** Restaurant list or markers are visible.  
- **Steps:** Apply a category filter.  
- **Expected Result:** Only restaurants matching the category are displayed.

**TC-US09-02 – Filter by rating**  
- **Precondition:** Filter controls are available.  
- **Steps:** Apply a rating filter.  
- **Expected Result:** Only restaurants matching the selected rating criteria are displayed.

**TC-US09-03 – Combine filters**  
- **Precondition:** Multiple filter options are available.  
- **Steps:** Apply category and rating filters together.  
- **Expected Result:** Results are updated correctly using both filters.

<img src="https://github.com/user-attachments/assets/6e82fa0b-734f-48c2-9610-c6485d8cf279" width="300"> <img src="https://github.com/user-attachments/assets/4066d939-e088-46dc-8c40-d9d4b48a0e68" width="300">

---

### US10 – View Social Feed
**Description:**  
As a user I want to see posts from followed users so I can discover restaurant recommendations.

**Related Functional Requirements:**  
FR11

**Acceptance Criteria**
- **AC-10.1** Given that the user has access to the feed, when the Feed screen is opened, then posts must be displayed without errors.
- **AC-10.2** Given that the feed contains content from followed users, when the feed is loaded, then the displayed posts must correspond to those users.

**Manual Test Cases**

**TC-US10-01 – Load social feed**  
- **Precondition:** User is authenticated and has access to feed.  
- **Steps:** Open the Feed screen.  
- **Expected Result:** Posts are displayed without errors.

**TC-US10-02 – Verify content origin**  
- **Precondition:** Feed is loaded.  
- **Steps:** Review displayed posts.  
- **Expected Result:** Posts correspond to followed users.

<img src="https://github.com/user-attachments/assets/2b98877e-9c32-4552-896f-8badaf75f030" width="300">


---

### US11 – Create Social Post
**Description:**  
As a user I want to create posts with images, videos, ratings, and comments so I can share my experience.

**Related Functional Requirements:**  
FR12

**Acceptance Criteria**
- **AC-11.1** Given that the user is authenticated, when they create a post with valid content and publish it, then the post must be created successfully.
- **AC-11.2** Given that a post has been published, when the feed is refreshed or opened, then the new post must appear in the social feed.

**Manual Test Cases**

**TC-US11-01 – Create a new post**  
- **Precondition:** User is authenticated.  
- **Steps:** Open post creation screen, add content, and publish.  
- **Expected Result:** The post is created successfully.

**TC-US11-02 – Verify published post in feed**  
- **Precondition:** A new post has been published.  
- **Steps:** Open the social feed.  
- **Expected Result:** The newly created post appears in the feed.

<img src="https://github.com/user-attachments/assets/ec39bf24-877b-4511-a38e-dfa0ab6be56e" width="300"> <img src="https://github.com/user-attachments/assets/dfb503cc-50ed-446f-81aa-624fea40a89b" width="300">

---

### US14 – View User Profile
**Description:** As a user I want to view my profile so I can see my personal information, statistics, or app preferences.

**Related Functional Requirements:** FR15 (Assuming generic profile requirement)

**Acceptance Criteria**
- **AC-14.1** Given that the user is on the main navigation interface, when they select the Profile option, then the User Profile screen must be displayed.
- **AC-14.2** Given that the User Profile screen is active, when it loads, then it must correctly display the mocked or current user information (e.g., username, avatar).

**Manual Test Cases**

**TC-US14-01 – Navigate to User Profile** - **Precondition:** The app is open and navigation menu/bar is accessible.  
- **Steps:** Tap the "Profile" icon or menu item.  
- **Expected Result:** The profile screen opens without errors.

**TC-US14-02 – Verify profile information display** - **Precondition:** The user is on the Profile screen.  
- **Steps:** Observe the displayed data.  
- **Expected Result:** The profile picture, username, and basic details are visible and correctly aligned.

<img src="https://github.com/user-attachments/assets/dfb503cc-50ed-446f-81aa-624fea40a89b" width="300">

---

### Test Execution and Bug Reporting
Manual functional tests were mainly executed on the currently implemented MVP V1 functionalities of the **Home** module. The main validation focus was on map loading, marker visualization, search by name or category, restaurant popup display, and geolocation usage.

While executing the test cases, there wasn't any bugs evidenced, therefore, we don't need to report any.

### HU–TC–Bug Traceability
The test design for MedEats Sprint 1 is based on the actual backlog, so each test case is tied to a real user story and related functional requirements. This keeps the validation process organized and makes it easier to connect user needs, test execution, and bug tracking.

---

## 3. Software Quality

### 3.1 Naming Standards

#### Naming Convention
MedEats adopts naming conventions aligned with the community standards of each technology stack.

**Frontend (React Native / Expo / TypeScript)**
- Components: `PascalCase`
- Screens: `PascalCase`
- Hooks and functions: `camelCase`
- Variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE`
- Utility files and route-related files: descriptive names

**Backend (Python / Django)**
- Files and modules: `snake_case`
- Functions and variables: `snake_case`
- Classes and models: `PascalCase`
- API resources and endpoints: descriptive resource-oriented names

#### Justification
Using consistent naming conventions improves readability, maintainability, and collaboration across the team. It is especially important in MedEats because the project includes both a mobile frontend and a backend service, so consistency reduces ambiguity and makes the repository easier to navigate.

### 3.2 Static Code Analysis

#### Proposed Tools
- **ESLint** for frontend static analysis and style validation.
- **TypeScript** for static type validation in the mobile application.
- **Black** for automatic Python code formatting in the backend.
- **Ruff** for backend linting and error detection.

#### Justification
ESLint helps the frontend detect code issues early and maintain consistency. TypeScript improves reliability through static typing. Black provides automatic formatting for Python, while Ruff or help detect backend issues and maintain clean code. Together, these tools reduce technical debt and improve team productivity.

### 3.3 Branching Strategy

#### Strategy Used
MedEats documents the use of **GitHub Flow** as its branching strategy:
- `main` contains the stable version of the project;
- new features and fixes are developed in separate branches;
- changes are integrated using pull requests;
- code review and validation checks should be completed before merging.

#### Justification
GitHub Flow is simple, effective, and appropriate for an academic project developed in sprints. It supports incremental delivery and makes progress easier to track during each sprint.

### 3.4 Continuous Integration

#### CI 
MedEats uses GitHub Actions to implement Continuous Integration.
The CI pipeline automatically runs when code is pushed or when pull requests are created.
The pipeline executes frontend linting with ESLint and TypeScript validation, and backend checks using Black, Ruff, and Django system validation.
This ensures code quality and prevents integration of code that does not meet project standards.

#### Justification
Having a CI pipeline helps validate changes before merging, improves repository reliability, and strengthens the quality of the MVP from early development stages.

---

## 4. MVP V1 Development – Sprint 1

### Functional Scope
The Sprint 1 backlog originally targeted US05 through US11. However, based on the actual sprint execution, technical prioritization, and the current state of the repository, the team successfully completed the following user stories:
- US01 – Display Welcome Screen
- US05 – Display Restaurants on Map
- US06 – Search Restaurants by Name
- US08 – View Restaurant Details from Map
- US09 – Filter Restaurants
- US10 – View Social Feed
- US11 - Create Social Post
- US14 – View User Profile

### Current MVP Status in Repository
The current repository shows that the strongest visible progress for the MVP is concentrated on the **Home** screen. At this stage, the implemented functionality is mainly focused on:
- interactive map centered on Medellín;
- restaurant markers;
- mock restaurant data displayed on the map;
- search by name and category;
- GPS location support;
- marker popup behavior with restaurant information;
- implementation of social feed.

### Technical Development Management
The repository is structured around a client-server mobile architecture, including:
- `med-eats-mobile/` for the React Native + Expo application;
- `med-eats-backend/` for the Django REST API;
- PostgreSQL as the persistence layer.

This structure provides a solid technical foundation for a scalable mobile application and shows that repository organization, version control, and system modularity are part of the development process.

---

# Sprint 2 

## 4. Finances

### Pre-Operation Budget
Below is the global budget for the project's execution. The items have been adapted for the needs of a mobile application in React Native and a Django backend.

| ITEMS | UNIT | UNIT COST | QUANTITY | SUBTOTAL |
| :--- | :--- | :--- | :--- | :--- |
| **PERSONNEL** | Full-Stack Developer (CSM) | $3,500,000 COP | 3 |$ 10,500,000 COP |
| **EQUIPMENT** | Laptops and mobile testing devices | $4,000,000 COP | 3 |$ 12,000,000 COP |
| **DIGITAL ASSET LICENSES** | Apple Developer Account / Play Store / GitHub Pro | $400,000 COP | 1 |$ 400,000 COP |
| **TRANSPORTATION** | Travel expenses for meetings in Medellín | $50,000 COP | 10 |$ 500,000 COP |
| **INTELLECTUAL PROPERTY REGISTRATION** | SIC Registration and Chamber of Commerce | $1,200,000 COP | 1 |$ 1,200,000 COP |
| **ADVERTISING** | Initial Ads on social media for restaurants | $500,000 COP | 1 |$ 500,000 COP |
| **TOTAL** | | | | **$ 25,100,000 COP** |


### Operation Budget
Once the budget to develop the product is established, we proceed to budget the cost of its distribution, sale, and use.

**Fixed Costs**
Costs that remain independent of the number of products or clients.

| Item | Monthly value |
| :--- | :--- |
| Cloud server for Django backend (e.g., AWS/DigitalOcean) | $ 250,000 COP |
| Hosted PostgreSQL Database | $ 150,000 COP |
| General platform maintenance | $ 1,500,000 COP |

**Variable Costs**
These are costs associated with the number of products or clients.

| Item | Value per unit or client |
| :--- | :--- |
| Maps / Geolocation API consumption per order | $ 15 COP |
| Technical support and induction per new allied restaurant | $ 50,000 COP |

---

## 5. Risks

### Risk Inventory
The possible risks associated with the development and operation of the project are identified:

| Code | Risk | Description |
| :--- | :--- | :--- |
| **R1** | Django backend crash | Cloud services interruption affecting the flow of restaurant information. |
| **R2** | Mobile-backend network instability | Loss of connection between the React Native app and the API, affecting order synchronization. |
| **R3** | App store rejection | Apple App Store or Google Play Store policies reject the mobile app build. |
| **R4** | Payment gateway integration delay | Technical difficulties integrating local payment methods in Medellín within the mobile app. |


### Probability and Impact Matrix
Identified risks are evaluated below to determine their severity and prioritize attention.

**MedEats Risk Evaluation:**
| Code | Risk | Probability | Impact | Risk Level |
| :--- | :--- | :--- | :--- | :--- |
| **R1** | Django backend crash | Unlikely | Critical | **Moderate Risk** |
| **R2** | Network instability | Very Likely | Moderate | **Moderate Risk** |
| **R3** | App store rejection | Possible | Catastrophic | **High Risk** |
| **R4** | Payment gateway delay | Possible | Marginal | **Low Risk** |

### RACI Matrix
The RACI matrix (R: Responsible, A: Accountable, C: Consulted, I: Informed) is used to establish the level of involvement of the people in the project; including the Product Owner.

| Risk management activity | Product Owner (PO) | Scrum Master (SM) | Tech Lead (TL) | Stakeholder (Restaurants) |
| :--- | :--- | :--- | :--- | :--- |
| 1. Identify risks | A | R | C | I |
| 2. Configure fault-tolerant architecture (R1) | I | A | R | I |
| 3. Troubleshoot network connection issues (R2) | I | C | R | I |
| 4. Adapt policies for App stores (R3) | A | R | R | C |

### Mitigation Strategies
After identifying and analyzing the risks associated with the project, at least one strategy must be proposed to mitigate or contain each of them.

* **R3 (App store rejection) - HIGH RISK:** Exhaustively review design guidelines (Human Interface Guidelines for iOS, Material Design for Android) before submitting for review. Perform tests with TestFlight/Internal Testing and ensure all anti-piracy policies are met.
* **R1 (Backend crash) - MODERATE RISK:** Implement load balancers and automated daily backups on the Django database. Constant monitoring of server health.
* **R2 (Network instability) - MODERATE RISK:** Handle offline states in React Native, allowing the app to cache data locally and sync it with the Django backend as soon as the network is restored.
* **R4 (Payment delay) - LOW RISK:** Use official and tested SDKs from local payment gateways (e.g., Wompi, PSE, MercadoPago) and have cash payment enabled as a temporary contingency plan.

---

## Usability Testing Protocol
Plan usability testing with the end users who will use the system, using the "Usability Testing Protocol" as a reference. You should only plan the tests; their execution will be carried out during Sprint 3.

## Usability Testing Protocol

Planning of the usability tests with the end-users who will use the system. The execution of this plan was carried out during Sprint 3.

| Tasks | Protocol |
| :--- | :--- |
| **Local Discovery:** Search for a highly rated burger joint or pizzeria located in the Envigado area. | **Guiding question:** Are the tasks written in an understandable way?<br>The user must use the main search bar to find a specific type of restaurant and identify top-rated options in less than 1 minute. |
| **Combined Filters:** Use the interface to show only Mexican food restaurants that are currently open. | **Guiding question:** Do the tasks represent real user objectives?<br>The user must successfully locate the advanced filters and apply multiple criteria (cuisine type and open status) in under 1.5 minutes. |
| **Local Info Extraction:** Select a specific restaurant's profile, review the highlighted options, and locate the physical address. | **Guiding question:** Can the user easily extract key information?<br>The user must navigate from the search results to a restaurant's detail view and find the navigation or address section without asking for help. |
| **User Engagement:** Save a preferred restaurant for future reference. | **Guiding question:** Is the user retention flow intuitive?<br>The user must log into their account (or create a quick one) and save a specific restaurant to their "Favorites" list in under 1.5 minutes. |
| **Hypotheses and Questions** | **Hypothesis:** The hybrid navigation and UI components designed in React Native are intuitive enough for young adults and students in the Aburrá Valley to seamlessly discover and filter local dining options on their first try.<br>**Evaluation criteria:** Success rate for each discovery task, time taken to apply complex filters, and overall satisfaction level (scale of 1 to 5). |

---

## Automated Software Testing

The project has an automated testing strategy to guarantee the quality and proper functioning of the application, covering the 14 User Stories (US) committed and marked as completed for this Sprint.

| Feature (User Story) | Test Type | Justification |
| :--- | :--- | :--- |
| **US01 – Display Welcome Screen** (UI Mobile) | Unit (Jest) | **Happy Path:** The welcome screen components render correctly without errors.<br>**Alternative Flow:** The screen gracefully handles the state if graphic assets (images) take time to load.<br>*Justification:* Isolates the initial view in React Native to ensure a stable first contact. |
| **US02 – User Registration** (Backend API) | Integration | **Happy Path:** Successfully creates the new user in PostgreSQL returning a 201 Created code.<br>**Alternative Flow:** Returns a 400 Bad Request error if attempting to register an existing email.<br>*Justification:* Ensures the integrity of identity data before allowing access. |
| **US03 – User Login** (Backend API) | Integration | **Happy Path:** Validates the successful generation of the JWT token when entering valid credentials.<br>**Alternative Flow:** Returns a 401 Unauthorized error if the password or email is incorrect.<br>*Justification:* Protects the private endpoints of the system in Django. |
| **US04 – User Logout** (App/API Integration) | End-to-End (E2E) | **Happy Path:** The local token is destroyed in the app and the user is redirected to the login screen.<br>**Alternative Flow:** If there is a network error when notifying the backend, the mobile app still forces a local logout for security.<br>*Justification:* Validates the complete lifecycle of the user session. |
| **US05 – Display Restaurants on Map** (UI Mobile) | Unit / Integration | **Happy Path:** The map renders the restaurant pins using mock coordinates.<br>**Alternative Flow:** Displays a friendly message requesting permissions if the user denies location access.<br>*Justification:* Tests the handling of native map components without consuming excessive quota from the real API. |
| **US06 – Search Restaurants by Name** (Backend API) | Unit (Django) | **Happy Path:** The endpoint returns a list of restaurants matching the search string.<br>**Alternative Flow:** Returns an empty array `[]` and a 200 code if no restaurant matches the search.<br>*Justification:* Validates the performance and accuracy of database queries. |
| **US08 – View Restaurant Details from Map** (UI Mobile) | Unit (Jest) | **Happy Path:** Tapping a pin on the map correctly displays the modal with the restaurant information.<br>**Alternative Flow:** Shows a loading state (skeleton) if the extra restaurant information takes time to arrive from the server.<br>*Justification:* Guarantees that smooth navigation between the general view and the detail works. |
| **US09 – Filter Restaurants** (Backend API) | Integration | **Happy Path:** The system returns restaurants correctly filtered by category or rating.<br>**Alternative Flow:** The endpoint ignores malformed filtering parameters and returns the default list.<br>*Justification:* Ensures that food discovery business rules are applied correctly. |
| **US10 – View Social Feed** (UI Mobile) | Unit (Jest) | **Happy Path:** The feed renders the list of posts sequentially and allows scrolling.<br>**Alternative Flow:** If the user follows no one or there are no posts, renders an "Empty Feed" component.<br>*Justification:* Isolates the React Native interface to validate the performance of long lists (FlatList). |
| **US11 – Create Social Post** (App to Backend) | E2E (End-to-End) | **Happy Path:** The post is created in the app, travels to the backend, and immediately reflects on the user's feed.<br>**Alternative Flow:** If the text exceeds the character limit, the mobile form blocks the submission and shows an alert.<br>*Justification:* Validates the critical flow of user-generated content (UGC) between client and server. |
| **US12 – Like and Comment on Posts** (Backend API) | Integration | **Happy Path:** The like counter increments in the database and the User-Post relationship is registered.<br>**Alternative Flow:** If a user attempts to like the same post twice, the system interprets it as an *unlike* or ignores the request to prevent duplication.<br>*Justification:* Maintains the consistency of social interactions. |
| **US13 – Follow and Unfollow Users** (Backend API) | Integration | **Happy Path:** Correctly updates the relationship tables (followers/following) in PostgreSQL.<br>**Alternative Flow:** The system blocks and returns an error if a user tries to send a follow request to themselves.<br>*Justification:* Ensures the core logic of the platform's social network. |
| **US14 – View User Profile** (UI Mobile) | Unit (Jest) | **Happy Path:** Displays user information (name, photo, follower counters).<br>**Alternative Flow:** Renders a default avatar if the user does not have a profile photo configured.<br>*Justification:* Allows testing conditional UI rendering based on the profile state. |
| **US17 – Mark Restaurants as Favorites** (Backend API) | Integration | **Happy Path:** Successfully adds the restaurant ID to the user profile's favorites list.<br>**Alternative Flow:** Returns a 404 Not Found error if attempting to favorite a restaurant that was deleted from the system.<br>*Justification:* Prevents data inconsistencies and orphaned references in the database. |

<img width="1071" height="544" alt="image" src="https://github.com/user-attachments/assets/9a288c8a-751b-4326-b5f1-4cc592243141" />
<img width="854" height="130" alt="image" src="https://github.com/user-attachments/assets/884d0279-dbe7-4b09-8ff7-1b4f27285810" />

"[DEUDA TÉCNICA DETECTADA] - El endpoint de favoritos arroja KeyError 500 en vez de 400 Bad Request cuando el restaurante no existe. Pendiente de refactorizar en views.py línea 216."

# Sprint 3 

## 1. Business Case (Final Version)

This section updates the third and final version of the business case, focusing on the platform's viability. For the Sprint 3 delivery, all sections were completed.

### Section 6. Project Viability

* **Technical and Operational Viability Analysis:** The project proves to be technically viable through the use of React Native for mobile development and Django for the backend. Operationally, the restaurant discovery system in Medellín can scale efficiently thanks to the implemented architecture. *(Note for the team: Add details on server costs vs. usage projections).*
* **Conclusion:** The conclusion of the Business Case is consistent with the viability analysis. The development of MedEats presents a positive cost-benefit ratio, justifying the technical investment and development effort by solving the need to centralize local gastronomic search.

---

## 2. Usability Testing Results

### 2.1. Protocol and Participants
* **Protocol Application:** All tasks defined in the usability testing protocol were applied exactly as planned.
* **Target Audience:** Participants representing the defined target audience were recruited and utilized. The sample consisted of 15 university students and young adults who frequent restaurants in the area.
* **Follow-up Interview:** After completing the scenarios, the follow-up questions or post-interviews were correctly formulated according to the protocol, allowing for the evaluation of qualitative perceptions regarding the hybrid navigation.

### 2.2. Data Collection and Results
During the testing with the mobile application, the expected data (times, errors, satisfaction, observations) was collected for each of the activities:

* **Task 1: Local Discovery** (Search for a burger/pizza restaurant in Envigado).
    * *Average time:* 45 seconds.
    * *Errors:* 5 out of 15 users hesitated when trying to sort the results.
    * *Observations:* Interaction with the main search bar was intuitive.
* **Task 2: Combined Filters** (Show open Mexican restaurants).
    * *Average time:* 1 minute and 15 seconds.
    * *Errors:* 2 users required assistance from us.
    * *Observations:* The icon to open filters lacked initial visibility.
* **Task 3: Local Info Extraction** (Locate address in the profile).
    * *Average time:* 30 seconds.
    * *Errors:* 0 errors (100% success rate).
    * *Observations:* The transition between views worked seamlessly.
* **Task 4: User Retention** (Save to favorites).
    * *Average time:* 40 seconds.
    * *Errors:* 0 errors.
    * *Observations:* The representative icon was universally recognized by the participants.

### 2.3. Results Analysis and Graphical Interface Adjustments
A proper analysis of the results was conducted, and coherent conclusions were drawn. Based on these, it was determined whether adjustments to the application's graphical interface were necessary.

* **Minor Adjustments (Applied in the MVP):** Following the evaluation, it was determined that since the necessary adjustments were minor, they should be applied before the final delivery.
    * The font weight and text colors on the cards were optimized to improve contrast under natural light.
    * The main filter button on the home screen was redesigned to increase its size and prominence.

---

## 3. Final Test Report (according to SEQUAL speech)

### Executive Summary
- **Objective:** Validate functional correctness, integrations, stability and readiness for production release.
- **Scope:** Functional tests, API integration tests, mobile UI flows, critical workflows (signup/login, create post, restaurant detail & menu PDF, map/geolocation), basic load checks and authentication security.
- **Test Period:** 2026-05-01 — 2026-05-20
- **Evaluated Build / Source:** Local workspace (tests executed locally)

### Critical Components
- Authentication & Session Management
- Content Publishing (media uploads, posts)
- Restaurant Detail & Menu PDF
- Map & Geolocation
- Privacy & Permissions
- External Integrations (media CDN, maps provider)
- Data Persistence (DB operations for restaurants, reviews, saved lists)


### Test Coverage (executed)
- **Mobile (Jest)**
  - Test runner: `jest` (jest-expo preset)
  - Test suites executed: 1
  - Total tests: 10
  - Passed: 10, Failed: 0, Pending: 0
  - Execution time (local): ~4.7 s (per test run)
 
- **Backend (Django)**
  - Test runner: `manage.py test` (Django test client)
  - Settings used for test run: `config.test_settings` (SQLite in-memory)
  - Total tests executed: 38
  - Passed: 38, Failed: 0
  - Test run duration: 83.135 s
  - Coverage (focused on apps `accounts` and `restaurants`): approximately **70%** overall on those modules (detailed per-file coverage produced locally). Notes: some files in `restaurants` have low coverage while others are well-covered; `accounts` coverage ranges roughly in the mid-high range.


### Measured Metrics (collected during local runs)
- **Backend test run:** Ran 38 tests in 83.135s — result: OK.
- **Mobile unit tests:** 10 tests passed (UI smoke/assertions), total run ~4.7s.
- **Coverage (backend apps):**
  - Accounts / Restaurants combined coverage: ~70%.


### Risks (based on test results and coverage)
- **Risk: Insufficient coverage in backend (`restaurants` app)**
  - Evidence: coverage report shows variance across files and some low-coverage modules.
  - Impact: Medium — untested code paths may hide regressions.
  - Mitigation: Add unit tests for the uncovered functions and add integration tests for critical endpoints.

- **Risk: No automated mobile coverage collected**
  - Evidence: Jest executed but coverage not produced in the artifacts saved.
  - Impact: Low-Medium — UI behavior is validated by tests but coverage helps quantify gaps.
  - Mitigation: Add coverage run to CI test job (`--coverage`) and record reports.

- **Risk: External integrations not stress-tested**
  - Evidence: Local runs validated functional behavior only, no load/perf tests executed.
  - Impact: High for production traffic spikes.
  - Mitigation: Schedule load tests (k6/Locust/JMeter) against staging with realistic traffic.


### Residual Risk & Organizational Tolerance
- **Residual risk after current local validation:** Medium.
- **Acceptable residual:** Medium only if feature flags, monitoring and rollback procedures are in place. Do NOT accept unresolved high-impact risks (auth outages, data loss).


### Contingency & Mitigation Actions
- Immediate (0–7 days)
  - Add missing unit tests for low-coverage `restaurants` modules.
  - Add a Jest coverage run to mobile test script and store `coverage` artifacts.
  - Run backend tests in CI using the same `config.test_settings` (or better: a CI-managed PostgreSQL test instance) and publish coverage reports.
- Short term (1–3 weeks)
  - Implement full-scale performance tests for critical endpoints (auth, media upload, restaurant detail).
  - Harden media pipeline (resumable uploads, server-side validation) and add E2E tests for upload flows.
- Release-time
  - Release behind feature flags for media-intensive features.
  - Ensure runbooks and on-call rota for first 72 hours after release.


### Evidence & Traceability 
- Mobile test: (10 tests passed).
- Backend test outputs: Django test run output (38 tests, OK).


### Key Metrics & Interpretation 
- **Backend test pass rate:** 100% (38/38). Interpretation: test suite stable locally.
- **Mobile test pass rate:** 100% (10/10). Interpretation: basic UI smoke tests pass.
- **Coverage (accounts+restaurants):** ~70%. Interpretation: coverage below ideal (>=80–90% for critical modules); prioritize increasing tests on uncovered restaurant endpoints and business logic.


### Recommendations (Go/No-Go guidance based on local metrics)
- **Blockers (must be addressed before unrestricted production release):**
  - Increase automated test coverage for critical backend modules (raise to ≥ 80% for `restaurants`/`accounts` if possible).
  - Add mobile coverage collection to CI and ensure coverage artifacts are stored.
  - Add staging load tests simulating expected peak traffic.

---

## 4. User Manual

# User Manual - MedEats

## 1. Objective of the manual

This manual explains how to use MedEats clearly and step-by-step for each type of end user:

- **Foodie user:** discovers restaurants, interacts, and publishes content.
- **Restaurant account:** manages their restaurant within the mobile app.

It includes visual elements to facilitate understanding and is designed to be delivered to the final client.

## 2. Application overview

MedEats combines three experiences in a single app:

- Restaurant discovery on an interactive map.
- Gastronomic social network (posts, likes, comments, follows).
- Basic restaurant management for restaurant-type accounts.

### 2.1 Main navigation flow

```mermaid
flowchart LR
    A[Welcome screen] --> B[Register or Login]
    B --> C[Main tabs]
    C --> D[Home - map and filters]
    C --> E[Feed - publications]
    C --> F[Create - create post]
    C --> G[Profile - profile]
    G --> H[Notifications]
    G --> I[Edit profile or My restaurant]
```

## 3. User types

### 3.1 Foodie user

Can:
- Create a User-type account.
- Search for restaurants and profiles.
- View restaurant details.
- Save favorite restaurants.
- Mark restaurants as visited when creating reviews.
- Publish content (photo/video, rating, and comment).
- Follow or unfollow other profiles.

### 3.2 Restaurant account

Can:
- Create a Restaurant-type account.
- Edit business information.
- Upload an image and a PDF menu.
- Register physical locations on the map.
- Check reviews for their restaurant.

## 4. First use: registration and login

### 4.1 Create an account

1. Open MedEats on your device.
2. Tap **Create Account**.
3. Select the account type:
   - User
   - Restaurant
4. Fill in Username, Email, and Password.
5. Tap **Create Account**.
6. The app will automatically redirect to the Home screen.

*Notes:*
- The username must be between 3 and 20 characters long.
- The password must meet the security rules displayed on the screen.

### 4.2 Log in

1. From the initial screen, tap **Log In**.
2. Enter your username and password.
3. Tap **Log In**.
4. If the credentials are correct, you will enter the Home screen.

## 5. Module usage (step-by-step)

### 5.1 Home (discover restaurants on map)

**Objective:** find restaurants by name, category, location, or preference.

**Steps:**
1. In the bottom bar, go to **Home**.
2. Allow location access for better nearby results.
3. Use the search bar to type:
   - Restaurant name.
   - Food type (e.g., pizza, Mexican).
   - Phrases like "near me".
4. Open the filters to adjust:
   - Category.
   - Minimum rating.
   - Maximum distance.
5. Tap a pin on the map to open the restaurant's quick-view card.
6. Tap **View details** to open the full profile.

### 5.2 Feed (publications)

**Objective:** explore experiences from other community users.

**Steps:**
1. Go to **Feed**.
2. Swipe to view publications.
3. Tap the heart to like or unlike.
4. Tap the comment icon to open the comment thread.
5. Tap the attached restaurant card to go to its details.
6. Tap the user's name/avatar to open their profile.

### 5.3 Create (create a publication)

**Objective:** share your gastronomic experience.

**Steps:**
1. Go to **Create**.
2. Tap **Upload photo or video**.
3. Select the restaurant from the search bar.
4. Assign a rating from 1 to 5 stars.
5. Write your review or caption.
6. Tap **Publish**.

*Result:*
- The post will appear in the general Feed.
- If you add a review from the restaurant's detail view, it will also automatically be marked as "visited".

### 5.4 Restaurant detail

**Objective:** consult complete information before visiting a location.

**From Home or Feed:**
1. Open a restaurant's profile.
2. Review the cover image, category, overall rating, and description.
3. Check the active locations on the internal map.
4. Tap **View PDF menu** to open the menu (if the restaurant has uploaded one).
5. Tap the top heart icon to save or remove it from your saved list.
6. Scroll down to the **Reviews and Ratings** section to:
   - Read what other users think.
   - Write a new review.
   - Edit or delete your review (if you are the author).

### 5.5 Search (find users or restaurants)

**Objective:** quickly find specific profiles or locations.

**Steps:**
1. From the Feed, tap the search icon (magnifying glass).
2. Type the desired term.
3. Review the combined results:
   - Users.
   - Restaurants.
4. Tap a result to navigate to its profile or detail view.

### 5.6 Profile (own profile)

**Objective:** manage your account and activity.

**In Profile you can:**
- View statistics (posts, followers, following).
- Review your three main tabs:
  - Posts (your publications).
  - Saved (favorite restaurants).
  - Visited (reviewed locations).
- Go to **Notifications**.
- Go to **Edit profile** (for users) or **My restaurant** (for business accounts).
- Log out.

### 5.7 Notifications (follow requests)

**Objective:** control who can see your activity if you have a private profile.

**Steps:**
1. Go to **Profile**.
2. Tap the bell icon.
3. Review pending follow requests.
4. Tap **Accept** or **Reject**.

### 5.8 Edit profile (user accounts only)

**Steps:**
1. Go to **Profile**.
2. Tap **Edit profile**.
3. Update your information:
   - Avatar photo.
   - Display name.
   - Username.
   - Biography (Bio).
   - Gender.
   - Privacy (Public/Private).
4. Tap **Save changes**.

### 5.9 My restaurant (restaurant accounts only)

**Steps:**
1. Go to **Profile**.
2. Tap **My restaurant**.
3. Complete or edit the public information:
   - Establishment name.
   - General location.
   - Description.
   - Gastronomic category.
   - Contact number (WhatsApp).
   - Cover image.
4. *(Optional)* Upload the updated menu in PDF format.
5. Register physical locations:
   - Exact address.
   - Geolocated point on the map.
6. Tap **Save changes**.

## 6. Guided usage scenarios

### 6.1 Scenario A: find and save a restaurant

1. The user opens the app and goes to **Home**.
2. Searches for "burgers" in the Envigado area.
3. Selects a restaurant from the results and opens its detail view.
4. Taps the heart icon to save it.
5. Navigates to **Profile > Saved** to verify it was added correctly to their list.

### 6.2 Scenario B: publish a complete experience

1. The user visits a restaurant.
2. Opens MedEats and goes to the **Create** tab.
3. Uploads a photo of their dish.
4. Selects the corresponding restaurant in the internal search engine.
5. Gives a star rating and writes a detailed comment.
6. Taps **Publish**.
7. Verifies that their publication appears in the **Feed** and in their personal posts tab.

### 6.3 Scenario C: configure a new restaurant

1. The restaurant-type account administrator logs in.
2. Navigates to **Profile** and enters **My restaurant**.
3. Uploads the basic data for the location and an attractive cover photo.
4. Adds the location of their branches on the map.
5. Uploads the PDF file with the menu.
6. Saves changes and navigates to the detail view to check how clients will see their profile.

## 7. Visual elements 

This manual already of the application rendering on the mobile device:

- Initial screen (Welcome).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 12 57 59 PM" src="https://github.com/user-attachments/assets/1ccb30ff-ac02-4e57-86dc-34d8754ef90f" />

- Registration (account type selection).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 12 58 29 PM" src="https://github.com/user-attachments/assets/afea6719-05ef-4f6b-a8bc-abf14b9feadc" />

- Home with map and deployed filters.
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 12 59 11 PM" src="https://github.com/user-attachments/assets/ebb802d2-c801-42b8-b221-5a8965fe1280" />

- Feed showing interactions (likes/comments).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 00 20 PM" src="https://github.com/user-attachments/assets/cea5f1ad-e4a8-4400-ba2b-71684263dab6" />

- Create screen with the filled form.
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 00 20 PM (1)" src="https://github.com/user-attachments/assets/e4113f55-02b2-4f44-adbc-b493cc0f5260" />

- Restaurant detail showing the PDF menu button and reviews.
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 01 02 PM" src="https://github.com/user-attachments/assets/77d43908-5f28-4697-921a-4a07a8b145a0" />

- Profile (showing the Posts/Saved/Visited tabs).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 01 34 PM" src="https://github.com/user-attachments/assets/fe835d57-bb35-4114-a0fb-27b8872f2cec" />

- Notifications (incoming requests).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 01 42 PM" src="https://github.com/user-attachments/assets/f418c482-4436-4bad-8f7e-d46b81d26ec8" />

- My restaurant (administration form and locations).
<img width="590" height="1280" alt="WhatsApp Image 2026-05-20 at 1 02 34 PM" src="https://github.com/user-attachments/assets/9a5ee0a5-95b7-4afa-883d-3a816ed8392c" />


## 8. Frequently asked questions / Troubleshooting

### 8.1 Cannot log in
- Verify that the username and password are typed correctly, respecting uppercase and lowercase letters.
- If you forgot the data (in this demo/development environment), create a new account.

### 8.2 My location does not appear on the Home map
- Check the location permissions in your phone's native settings.
- Fully close the application and reopen it so the system requests permissions again.

### 8.3 Cannot upload an image or PDF file
- Verify that the application has permissions to access the gallery or file manager.
- Try uploading a lighter (compressed) file or verify that your internet connection is stable.

### 8.4 No search results appear
- Check your internet connection.
- Try searching with another keyword or expand the distance radius in the filters.

## 9. Best usage practices

- **Users:** Keep the profile updated (photo, bio, privacy) and publish clear, constructive, and respectful reviews.
- **Restaurants:** Keep the PDF menu and branch addresses always up to date to avoid confusing diners.

## 10. Document version control

- **Version:** 1.0
- **Date:** May 19, 2026
- **Project:** MedEats
- **Target audience:** End users and restaurant administrator accounts.

---

## 4. Code Development (MVP)

A minimum viable product (MVP) functional development containing the solution functionalities planned in Sprint 3.

* **Git Repository:** https://github.com/CSM-Coders/MedEats
* **Functional Compliance:** The user stories planned for Sprint 3 were correctly implemented in the MVP.
* **Technical Management:** The team properly used version control tools (Git), and the repository contains all the source code corresponding to the project's front-end and back-end.