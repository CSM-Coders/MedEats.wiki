# Deliverable 1: Project Definition and Software Requirements Specification
Project Name: MedEats

Introduction

1.1 Product Perspective

FoodieMed is a standalone mobile application designed to help users in Medellín discover restaurants and share gastronomic experiences through a social platform integrated with a city map. The system combines geolocation services, social networking features, and AI-based search to provide a unified platform for restaurant discovery and recommendations.

The system includes:

a) System Interfaces

- Interactive map interface using Google Maps SDK.

- Social feed interface similar to Instagram.

- REST API interface between mobile app and backend services.

b) User Interfaces

- Mobile application developed using Flutter for Android and iOS.

- Responsive and touch-optimized UI for smartphones.

c) Hardware Interfaces

- Smartphones and tablets with GPS, camera, and internet connectivity.

d) Software Interfaces

- Backend developed using Django REST Framework.

- Database system using MongoDB for users, restaurants, posts, and reviews.

- AI module implemented in Python using NLP libraries for semantic search.

e) Communication Interfaces

- RESTful HTTP/HTTPS communication between client and server.

f) Memory

- Cloud database storage (MongoDB Atlas).

- Cloud media storage using Firebase Storage or AWS S3.

g) Operations

- 24/7 online operation with real-time updates of restaurant data and social content.

h) Site Adaptation

- Initially designed for Medellín with scalable architecture for expansion to other cities.

1.2 Product Functions

- The platform will allow users to:

- View restaurants on an interactive map of Medellín.

- Search restaurants by name or food category using AI-based semantic search.

- View restaurant details including images, ratings, reviews, and menu.

- Register and log in using email authentication.

- Create posts with photos, videos, ratings, and comments.

- Follow other users and interact with posts through likes and comments.

- View a personalized feed of gastronomic content.

- Maintain a personal profile with visited restaurants and ratings.

1.3 User Characteristics

The target users are residents and visitors of Medellín interested in gastronomy. Users are expected to have experience with smartphones and social media platforms. The interface will be intuitive and similar to popular applications such as Instagram and Google Maps, requiring no technical expertise.

1.4 Limitations

a) Regulatory policies: Compliance with Colombian data protection laws.
b) Hardware limitations: Requires GPS-enabled mobile devices and internet connection.
c) Interfaces to other applications: Integration with Google Maps API and optional social login services.
d) Parallel operation: Must handle concurrent users and multimedia uploads.
e) Audit/control functions: Logging of user posts, reviews, and interactions.
f) Safety/security considerations: User authentication and content moderation.
g) Criticality: Medium.
h) Physical/mental considerations: Optimized for mobile use with no advanced accessibility features in the initial version.

2. References

- References include:

- Google Maps SDK Documentation

- Flutter Documentation

- Django REST Framework Documentation

- MongoDB Documentation

- Firebase Storage Documentation

- ISO/IEC/IEEE 29148:2011 Standard

- Academic example projects: NAX, TalentSwap, FridgeToFeast

3. Specific Requirements
3.1 Functional Requirements (FR)

FR01: While the user is on the home screen, the system should display the map of Medellín with restaurant markers. (S)

FR02: The system shall allow the user to search restaurants by name using the search bar. (M)

FR03: The system shall allow the user to search restaurants by food category using AI-based semantic search. (C)

FR04: If the user selects a restaurant marker, then the system shall display restaurant details including name, images, rating, location, and menu. (M)

FR05: The system shall allow users to register and log in using email authentication. (C)

FR06: The system shall provide a social feed displaying posts from followed users. (M)

FR07: The system shall allow users to create posts with images, videos, ratings, and comments. (M)

FR08: The system shall allow users to like and comment on posts. (M)

FR09: The system shall allow users to follow and unfollow other users. (M)

FR10: The system shall provide a profile page displaying user posts, visited restaurants, and ratings. (M)

FR11: The system shall allow users to view reviews and ratings of restaurants. (S)

FR12: The system shall allow an admin to manage restaurant data. (S)

FR13: The system could provide AI-based restaurant recommendations based on user preferences. (C)

FR14: The system shall store user-generated reviews associated with restaurants. (S)

3.2 Usability Requirements (UR)

UR01: The system shall fit the Map and Feed pages on 360–414 px-wide screens without horizontal scrolling, and all tappable controls shall be ≥ 44×44 px.

UR02: Users shall complete registration and login in ≤ 3 taps after entering each flow (excluding typing).

UR03: On a 10 Mbps connection, Map and Feed pages shall load in ≤ 3.0 s at the 80th percentile.

UR04: After submitting a post or review, the system shall show a success or error message within 1 s of the server response.

UR05: The UI shall use contrasting colors, base font size ≥ 16 px, and visible focus indicators for accessibility.

3.3 Logical Database Requirements (LDR)

LDR01: Store user data (email, password, profile info).

LDR02: Store restaurant data (name, category, location, images, menu).

LDR03: Store posts (images, videos, captions, ratings).

LDR04: Store user relationships (followers/following).

LDR05: Store reviews and ratings linked to restaurants and users.

3.4 Constraints (C)

C01: The mobile application shall be developed using Flutter.

C02: The backend shall be implemented using Django REST Framework.

C03: MongoDB shall be used as the primary database.

C04: Google Maps SDK shall be used for map visualization and geolocation.

C05: Cloud storage (Firebase Storage or AWS S3) shall be used for multimedia content.

C06: AI-based search shall be implemented using Python NLP techniques or external AI services.