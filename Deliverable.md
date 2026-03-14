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

# Sprint 1 – Master Document Adapted for **MedEats**

## 1. Business Case – First Version

### 1.1 Business Description

#### Business Description
MedEats is a mobile application focused on helping users discover restaurants in Medellín. Its main purpose is to centralize restaurant search, map visualization, and social interaction around food experiences in a single platform. The project was created because users currently need to switch between multiple platforms such as Google Maps, Instagram, TikTok, and personal recommendations in order to decide where to eat, which causes information to be scattered, unstructured, and difficult to compare.

#### Mission
To help residents and tourists in Medellín discover restaurants and food experiences through an intuitive mobile application that combines geolocation, intelligent search, and social interaction.

#### Vision
To become the leading platform in Medellín for discovering, exploring, and sharing food experiences by integrating reliable information, real-time location, and community-driven recommendations.

---

### 1.2 Market Analysis

#### Market Research
The preliminary market analysis is based on the problem identified in Deliverable 1: restaurant-related information is currently fragmented across different platforms, each solving only part of the problem. Google Maps provides location and basic reviews, while Instagram and TikTok are more focused on visual and social content. However, none of these platforms properly centralize geographic restaurant exploration together with the social food experience in Medellín.

From this perspective, MedEats can differentiate itself through three key elements:

1. An interactive map focused on Medellín.  
2. Restaurant search by name or food category.  
3. A social food layer for sharing reviews, photos, and experiences.

#### Market Segmentation
The target market can be divided into the following segments:

**1. Medellín residents**  
People who want to discover new restaurants, compare nearby options, and explore different food categories.

**2. Tourists and visitors**  
Users who do not know the city well and need a visual, fast, and reliable way to find places to eat.

**3. Foodies and food content creators**  
Users interested not only in finding restaurants, but also in sharing opinions, photos, videos, and recommendations with others.

#### Target Customers
The primary target customer for MedEats is a mobile user with basic knowledge of apps and social media who wants to find restaurants in a more efficient and visual way. Their main needs are:

- discovering nearby or relevant restaurants;
- filtering or searching by type of food;
- viewing basic information before making a decision;
- relying on other users’ experiences;
- reducing the time spent searching across multiple platforms.

---

### 1.3 Product or Service

#### Product / Service Description
MedEats is a mobile application developed with **React Native + Expo** for the frontend and **Django + Django REST Framework + PostgreSQL** for the backend. Its architecture includes a mobile app connected to a REST API and map/geolocation services.

For the general product scope, Deliverable 1 defines functionalities such as:

- displaying restaurants on an interactive map;
- searching restaurants by name;
- searching by category or type of food;
- viewing restaurant details;
- sharing reviews and content;
- following other users and interacting socially.

However, for **Sprint 1**, the MVP V1 is focused on the **Home** module, which currently includes:

- a map centered on Medellín;
- mock restaurants displayed on the map;
- map markers;
- search by name and category;
- location permission request;
- current user location;
- a button to recenter the map;
- a popup showing image, rating, category, and access to details.

#### Value Proposition
The value proposition of MedEats is to **bring together geographic restaurant exploration and social food interaction in a single mobile application**, reducing information fragmentation and improving user decision-making. Its main differentiators compared to general-purpose platforms are:

- a local focus on Medellín;
- a visual mobile experience based on maps;
- restaurant-oriented search;
- future scalability toward personalized and social recommendations.

---
## 2. Manual Functional Testing – Sprint 1

According to the real Sprint 1 planning in the project backlog, the user stories for this sprint are **US05 to US11**.

### US05 – Display Restaurants on Map
**Description:**  
As a user I want to see restaurants displayed on a map so I can discover food places visually.

**Related Functional Requirements:**  
FR05, FR09

**Acceptance Criteria**
- Map loads correctly on the home screen.
- Restaurant markers are visible.
- Map interaction does not block the UI.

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

---

### US06 – Search Restaurants by Name
**Description:**  
As a user I want to search restaurants by name so I can find specific places easily.

**Related Functional Requirements:**  
FR06

**Acceptance Criteria**
- Search returns matching restaurants.
- Results update in real time.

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

---

### US07 – AI-Based Restaurant Search
**Description:**  
As a user I want to search restaurants by food category using AI so I receive smarter results.

**Related Functional Requirements:**  
FR07

**Acceptance Criteria**
- Food category searches return relevant restaurants.
- Results improve the discovery experience.

**Manual Test Cases**

**TC-US07-01 – Search by food category**  
- **Precondition:** Search feature is available.
- **Steps:** Enter a food category such as sushi, burgers, or coffee.
- **Expected Result:** Relevant restaurants are displayed.

**TC-US07-02 – Verify relevance of results**  
- **Precondition:** Category search is executed.
- **Steps:** Review the returned restaurants.
- **Expected Result:** The returned options are related to the requested category.

---

### US08 – View Restaurant Details from Map
**Description:**  
As a user I want to see restaurant details when selecting a marker so I can learn more about the place.

**Related Functional Requirements:**  
FR08

**Acceptance Criteria**
- Selecting a marker opens restaurant details.
- Correct restaurant information is displayed.

**Manual Test Cases**

**TC-US08-01 – Open details from marker**  
- **Precondition:** Map with restaurant markers is displayed.
- **Steps:** Tap a restaurant marker.
- **Expected Result:** Restaurant details are opened.

**TC-US08-02 – Verify correct restaurant information**  
- **Precondition:** Restaurant details are displayed.
- **Steps:** Compare selected marker with displayed information.
- **Expected Result:** The displayed information matches the selected restaurant.

---

### US09 – Filter Restaurants
**Description:**  
As a user I want to filter restaurants by category, rating, or distance so I can find relevant options.

**Related Functional Requirements:**  
FR10

**Acceptance Criteria**
- Filters correctly update displayed restaurants.
- Filters can be combined.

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

---

### US10 – View Social Feed
**Description:**  
As a user I want to see posts from followed users so I can discover restaurant recommendations.

**Related Functional Requirements:**  
FR11

**Acceptance Criteria**
- Feed displays posts from followed users.
- Feed loads correctly without errors.

**Manual Test Cases**

**TC-US10-01 – Load social feed**  
- **Precondition:** User is authenticated and has access to feed.
- **Steps:** Open the Feed screen.
- **Expected Result:** Posts are displayed without errors.

**TC-US10-02 – Verify content origin**  
- **Precondition:** Feed is loaded.
- **Steps:** Review displayed posts.
- **Expected Result:** Posts correspond to followed users.

---

### US11 – Create Social Post
**Description:**  
As a user I want to create posts with images, videos, ratings, and comments so I can share my experience.

**Related Functional Requirements:**  
FR12

**Acceptance Criteria**
- User can create and publish a post.
- Post appears in the social feed after publishing.

**Manual Test Cases**

**TC-US11-01 – Create a new post**  
- **Precondition:** User is authenticated.
- **Steps:** Open post creation screen, add content, and publish.
- **Expected Result:** The post is created successfully.

**TC-US11-02 – Verify published post in feed**  
- **Precondition:** A new post has been published.
- **Steps:** Open the social feed.
- **Expected Result:** The newly created post appears in the feed.


---

### Test Execution and Bug Reporting
Manual functional tests were executed on the implemented MVP V1 functionalities of the Home module. The tests focused on map loading, marker visualization, search by name/category, restaurant popup display, and geolocation usage. Evidence should be attached through screenshots, recordings, or issue links in the project management tool.

### Traceability Between User Stories, Test Cases, and Bugs
Each test case is directly associated with a Sprint 1 user story and its acceptance criteria. If a test case does not meet the expected result, the issue must be registered as a bug in the project management tool and linked to the corresponding user story. This ensures traceability between user needs, functional validation, and bug fixing.

---

## 3. Software Quality

### 3.1 Naming Standards

#### Proposed Convention
For MedEats, a naming convention aligned with the best practices of each technology stack is adopted:

**Frontend (React Native + TypeScript)**
- components: `PascalCase`
- hooks and functions: `camelCase`
- utility files: `camelCase` or descriptive names
- screens: `PascalCase`
- constants: `UPPER_SNAKE_CASE`

**Backend (Django + Python)**
- files and modules: `snake_case`
- functions and variables: `snake_case`
- classes: `PascalCase`
- Django models: `PascalCase`
- REST endpoints: descriptive and resource-oriented names

#### Justification
This convention improves readability, maintainability, and collaborative work. It also aligns with common practices in TypeScript/React Native and Python/Django, reducing ambiguity in a full-stack project with two separate codebases.

---

### 3.2 Static Code Analysis

#### Proposed Tools

**Frontend**
- ESLint for style consistency and error detection.
- TypeScript for static type validation.

**Backend**
- Ruff or Flake8 for linting.
- Black for automatic Python code formatting.

#### Justification
On the frontend, ESLint helps detect common errors, style inconsistencies, and bad practices before running the app. On the backend, Ruff or Flake8 help maintain a clean codebase, while Black ensures automatic and consistent formatting. These tools reduce technical debt from Sprint 1 and improve collaboration between frontend and backend development.

---

### 3.3 Branching Strategy

#### Proposed Strategy
The project adopts **GitHub Flow**:

- `main` contains the stable version.
- each new feature or fix is developed in an independent branch;
- changes are integrated through pull requests;
- before merging, code review and automatic checks should be completed.

#### Justification
GitHub Flow is a simple and effective strategy for small teams and academic projects with sprint-based deliveries. It supports frequent integration without unnecessary complexity.

---

### 3.4 Continuous Integration
As a software quality improvement, it is recommended to configure a continuous integration pipeline in GitHub Actions to automatically run linting and basic validations for both frontend and backend before accepting changes into `main`. This would help block merges when checks fail and strengthen the quality of the MVP from early stages.

---

## 4. MVP V1 Development – Sprint 1

### Functional Compliance

The Sprint 1 backlog includes the following user stories:
- US05 – Display Restaurants on Map
- US06 – Search Restaurants by Name
- US07 – AI-Based Restaurant Search
- US08 – View Restaurant Details from Map
- US09 – Filter Restaurants
- US10 – View Social Feed
- US11 – Create Social Post

These user stories represent the functional scope planned for Sprint 1 and are directly linked to functional requirements FR05 to FR12.

### Technical Development Management
The repository is clearly divided into frontend mobile and backend components:

- `med-eats-mobile/` for the React Native + Expo application;
- `med-eats-backend/` for the Django REST API;
- PostgreSQL as the persistence layer.

This structure provides a solid technical foundation for a client-server mobile application with future scalability. The repository also reflects version control usage and project organization through its folder structure and commit history.

---