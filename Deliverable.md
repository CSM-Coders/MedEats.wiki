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
- Mobile application developed using **Flutter**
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
## Sprint 1 Planing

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
**Technology:** Flutter (Dart)  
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

La arquitectura propuesta sigue un enfoque cliente-servidor basado en servicios, adecuado para aplicaciones móviles escalables. El cliente móvil desarrollado en React Native se comunica con una API REST central implementada en Django. Esta API actúa como punto de entrada único y orquestador de los diferentes servicios del sistema.
La separación en servicios permite: Escalabilidad futura del sistema, mantenimiento independiente de funcionalidades y mejor organización del código.
MongoDB Atlas fue seleccionado como base de datos por su flexibilidad para manejar datos no estructurados como publicaciones, reseñas e imágenes.
El uso de servicios externos como APIs de mapas y proveedores de IA permite integrar funcionalidades avanzadas sin aumentar la complejidad del backend.
Esta arquitectura cumple los requisitos no funcionales de: Escalabilidad, seguridad, mantenibilidad y rendimiento.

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

Escenario 1 – Buscar un restaurante

Tarea:
Encontrar un restaurante para almorzar en Medellín utilizando la aplicación.

Objetivo de evaluación:

Identificar si el usuario reconoce la pantalla principal.

Evaluar si encuentra fácilmente la función de búsqueda o exploración.

Resultado:
El usuario logró ubicar la sección de exploración y comprender el listado de restaurantes. Aunque le gustaría que haya una función parecida a "Street View" para ubicarse mejor.

Escenario 2 – Ver información del restaurante

Tarea:
Ingresar al perfil de un restaurante y revisar su información.

Objetivo de evaluación:

Validar si el usuario puede acceder a detalles del restaurante.

Verificar comprensión de rating, ubicación e imágenes.

Resultado:
El usuario pudo acceder sin dificultad a la información del restaurante y entender los elementos visuales presentados. Aunque desea ver los comentarios de los ratings, desde 1 estrella hasta 5 estrellas.

Escenario 3 – Buscar restaurantes por tipo de comida

Tarea:
Encontrar restaurantes de comida italiana utilizando los filtros de la aplicación.

Objetivo de evaluación:

Validar si el usuario identifica la opción de filtrar por tipo de comida.

Evaluar la claridad de los filtros de categorías gastronómicas.

Verificar si el usuario entiende cómo aplicar y quitar filtros.

Resultado:
El usuario logró ubicar el buscador y escribir su solicitud, aunque en el prototipo todavía no está implementado la funcionalidad de esta sección.

Sugerencias del usuario:
Implementar filtros para buscar por precio y por cercanía. 
Implementar un sistema de recomendación según los gustos del usuario.