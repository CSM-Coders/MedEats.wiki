# Deliverable 1 Sprint 0
Project Name: MedEats

Product Definition

## Section 1. Project Generalities

### Problem Description and Software Solution

Problem Description

In Medellín, there is a large number of restaurants and food places distributed across the city. Users currently use multiple platforms such as Google Maps, Instagram, TikTok, and personal recommendations to find restaurants. However, this information is fragmented, not centralized, and not focused on social gastronomic experiences.

Google Maps provides location and basic reviews, but it is not designed as a social network. Instagram allows sharing photos and videos, but it does not provide geolocation-based restaurant search or structured restaurant information. As a result, users have difficulty discovering restaurants, comparing options, and making informed decisions.

Software Solution

To solve this problem, the project proposes MedEats, a mobile application that combines an interactive map of Medellín with a social network for food lovers. The application allows users to:

- View restaurants on a map

- Search restaurants by name or food type using AI-based search

- See restaurant details such as images, ratings, reviews, and menus

- Share photos, videos, and reviews

- Follow other users and interact with posts

- This solution centralizes restaurant discovery and social recommendations in a single platform.

### Project People and Roles

| Name | Institutional Email | Photo | Role |
|------|--------------------|-------|------|
| Camilo Álvarez | calvarezv1@eafit.edu.co | (Add photo) | Backend Developer / Requirements Analyst |
| Matías Monsalve | mmonsalvr1@eafit.edu.co | (Add photo) | Frontend Developer |
| Samuel Calderon | sscalderod@eafit.edu.co | (Add photo) | UI/UX Designer |

### Target Audience and Context

Target Audience

- MedEats is intended for:

- Residents of Medellín interested in discovering restaurants

- Tourists visiting Medellín

- Food enthusiasts (“foodies”) who like sharing gastronomic experiences

- Users are expected to have basic experience using smartphones and social media applications.

### Software and Hardware Context

Hardware Context:

- Smartphones and tablets with GPS and internet connection

- Software Context:

- Mobile application developed using Flutter

- Backend server providing a REST API

- Database system (MongoDB)

- Google Maps API for geolocation

- AI-based search services

### Interaction Process Description

User Types

- Regular User (Foodie User)

- Administrator

Interaction Process – Regular User

1. The user opens the MedEats mobile application.

2. The system displays the map with restaurant markers.

3. The user searches for a restaurant or a type of food.

4. The user selects a restaurant and views its details.

5. The user can post photos, videos, and reviews.

6. The user can follow other users and interact with posts (likes and comments).

Interaction Process – Administrator

1. The administrator logs into the admin system.

2. The administrator manages restaurant data (add, update, delete).

3. The administrator moderates user content if required.

### Glossary of Terms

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

### Functional Requirements (MedEats)

| ID   | Requirement                                                                 | Priority |
|------|------------------------------------------------------------------------------|----------|
| FR01 | The system shall display a welcome screen when the user opens the application. | S |
| FR02 | The system shall allow users to register using email and password authentication. | M |
| FR03 | The system shall allow registered users to log in using their credentials. | M |
| FR04 | The system shall allow authenticated users to log out from the application. | S |
| FR05 | The system should display the map of Medellín with restaurant markers on the home screen. | S |
| FR06 | The system shall allow users to search restaurants by name using the search bar. | M |
| FR07 | The system shall allow users to search restaurants by food category using AI-based semantic search. | C |
| FR08 | The system shall display restaurant details when a marker is selected, including name, images, rating, location, and menu. | M |
| FR09 | The system shall display restaurant locations using an external map service (e.g., Google Maps API). | M |
| FR10 | The system shall allow users to filter restaurants by category, rating, or distance. | S |
| FR11 | The system shall provide a social feed displaying posts from followed users. | M |
| FR12 | The system shall allow users to create posts with images, videos, ratings, and comments. | M |
| FR13 | The system shall allow users to like and comment on posts. | M |
| FR14 | The system shall allow users to follow and unfollow other users. | M |
| FR15 | The system shall provide a user profile page displaying posts, visited restaurants, and ratings. | M |
| FR16 | The system shall allow users to view reviews and ratings of restaurants. | S |
| FR17 | The system shall store user-generated reviews associated with restaurants. | S |
| FR18 | The system shall allow users to mark restaurants as favorites. | S |
| FR19 | The system shall allow an administrator to create, update, and manage restaurant data. | S |
| FR20 | The system shall allow an administrator to delete restaurant data. | S |
| FR21 | The system shall allow an administrator to moderate user-generated content such as reviews and posts. | S |
| FR22 | The system could provide an admin dashboard with analytics about user activity and restaurant interactions. | C |
| FR23 | The system could provide AI-based restaurant recommendations based on user preferences and interaction history. | C |
| FR24 | The system shall allow users to contact restaurants or the platform via WhatsApp deep links. | S |
