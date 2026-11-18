# Trip Planner

A full-stack travel planning application that helps users explore destinations, discover nearby places, find accommodation options, and organize trips with day-wise itineraries and budget estimates.

**Live Application:** https://trip-planner-psi-woad.vercel.app/

**Backend:** https://trip-planner-1523.onrender.com

**Repository:** https://github.com/diliprahul/Trip-Planner

---

## 1. About the Project

Trip Planner is a web application designed to simplify travel planning.

Instead of searching across multiple websites to organize a trip, users can use one application to explore destinations, discover places to visit, view hotel options, estimate expenses, and organize their travel plans.

The application uses a React frontend and a Java Spring Boot backend. It integrates mapping and location services, external APIs, and a relational database to support its travel-planning functionality.

## 2. Features

### Destination and Trip Planning
- Explore destinations and retrieve location information.
- Generate travel plans based on the selected destination and trip details.
- Organize travel activities into day-wise itineraries.

### Places Discovery
- Discover places and attractions around a destination.
- Retrieve geographical information for locations.
- Display discovered places on an interactive map.

### Hotel Discovery
- Explore accommodation options for the selected destination.
- View available hotel information returned by the integrated services.

### Budget Estimation
- Organize estimated travel expenses into three categories:
  - Budget
  - Standard
  - Premium
- Compare estimated costs to help plan travel expenses.

### Interactive Maps
- Display destinations and discovered places using OpenStreetMap.
- Use geographical coordinates to represent locations.
- Explore locations through an interactive map interface.

## 3. Technology Stack

### Frontend
| Technology | Purpose |
|---|---|
| React.js | Frontend application |
| Vite | Development server and build tool |
| JavaScript | Application logic |
| HTML5 | Page structure |
| CSS3 | Styling |
| Leaflet | Interactive maps |

### Backend
| Technology | Purpose |
|---|---|
| Java 21 | Backend programming language |
| Spring Boot | Backend application framework |
| Spring Web | REST API development |
| Spring Data JPA | Database operations |
| Maven | Dependency management and build |

### Database and Storage
| Technology | Purpose |
|---|---|
| MySQL | Relational database |
| Aiven | Managed MySQL database hosting |
| AWS S3 | Cloud object storage integration |

### External Services and APIs
| Service | Purpose |
|---|---|
| OpenStreetMap | Map data |
| Nominatim | Location search and geocoding |
| Overpass API | Discover geographical places and points of interest |
| Gemini API | AI-related travel planning functionality |
| OpenWeather API | Weather information integration |
| Brevo | Email delivery integration |

The availability of individual integrations depends on their configuration and API credentials.

### Deployment
- Frontend: Vercel
- Backend: Render
- Database: Aiven MySQL
- Cloud storage: AWS S3

## 4. Application Architecture

The application follows a frontend-backend architecture.

```text
             USER
               |
               v
       React + Vite Frontend
               |
               | REST API Requests
               v
       Java Spring Boot Backend
               |
       +-------+--------+
       |       |        |
       v       v        v
     MySQL  External   AWS S3
            Services
       |
       v
   Trip Data
```

### Request Flow

1. The user interacts with the React frontend.
2. The frontend sends HTTP requests to the Spring Boot backend.
3. The backend processes requests and communicates with the database or external services.
4. The backend returns responses through REST APIs.
5. The frontend displays the results, maps, places, hotel information, and trip details.

## 5. Project Structure

The repository contains separate frontend and backend applications.

```text
Trip-Planner/
│
├── trip-planner-backend/
│   ├── src/
│   │   ├── main/
│   │   │   ├── java/
│   │   │   │   └── com/tripplanner/backend/
│   │   │   └── resources/
│   │   │       └── application.properties
│   │   └── test/
│   ├── pom.xml
│   └── mvnw
│
├── frontend/
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── vite.config.js
│
└── README.md
```

*Note: The structure above is representative. Check the actual repository for the complete folder structure.*

## 6. Requirements

Before running the project locally, install:

- Java Development Kit (JDK) 21
- Node.js and npm
- MySQL 8 or a compatible MySQL server
- Git
- An IDE such as IntelliJ IDEA or VS Code

You will also need credentials for the external services you intend to use.

## 7. Download and Run the Project

### Step 1: Clone the Repository

```bash
git clone https://github.com/diliprahul/Trip-Planner.git

cd Trip-Planner
```

### Step 2: Configure the Database

Create a MySQL database:

```sql
CREATE DATABASE trip_planner;
```

Configure your database credentials in the backend environment or local configuration.

Do not use production database credentials in your local development environment.

### Step 3: Configure Environment Variables

The backend requires configuration for the database and the external integrations enabled in the application.

Typical configuration categories include:

| Configuration | Purpose |
|---|---|
| DB_HOST | MySQL server hostname |
| DB_PORT | MySQL server port |
| DB_NAME | Database name |
| DB_USER | Database username |
| DB_PASSWORD | Database password |
| AWS_REGION | AWS deployment region |
| AWS credentials | AWS access configuration |
| Gemini API key | Gemini integration |
| Weather API key | Weather integration |
| Brevo credentials | Email delivery |
| NOMINATIM_CONTACT_EMAIL | Nominatim contact information |
| NOMINATIM_USER_AGENT | Nominatim request identification |

Use the exact environment variable names defined in the backend configuration. Some integrations may be optional depending on the feature being used.

Never commit API keys, passwords, access tokens, or production credentials to GitHub.

### Step 4: Start the Backend

Open a terminal:

```bash
cd trip-planner-backend
```

On Windows:

```powershell
.\mvnw.cmd spring-boot:run
```

On Linux or macOS:

```bash
./mvnw spring-boot:run
```

The backend runs on:

```text
http://localhost:8080
```

Check the startup logs to confirm that the database connection and application initialization succeeded.

### Step 5: Start the Frontend

Open another terminal:

```bash
cd frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

The frontend will typically be available at:

```text
http://localhost:5173
```

Ensure the frontend API configuration points to your local backend.

## 8. How to Use the Application

1. Open the Trip Planner application.
2. Enter or select your travel destination.
3. Provide the trip details requested by the application.
4. Generate the travel plan.
5. Explore the suggested places on the interactive map.
6. Review the available hotel information.
7. Compare Budget, Standard, and Premium estimates.
8. Review the day-wise itinerary and organize your trip.

The available results depend on the destination, API responses, and configured services.

## 9. Important Notes

- Location search depends on Nominatim and its usage policies.
- OpenStreetMap and Overpass API availability and response times can vary.
- Nominatim requires an appropriate identifying User-Agent and contact information. Respect its usage policy and rate limits.
- External API integrations may require valid API credentials.
- AWS S3 access requires appropriate bucket permissions and AWS configuration.
- A local MySQL database or separately configured remote MySQL instance is required.
- The frontend and backend must be configured to communicate with the correct API URL.

## 10. Deployment Information

The project is deployed using:

- Vercel for the React frontend.
- Render for the Spring Boot backend.
- Aiven for managed MySQL hosting.
- AWS S3 for object storage.

For a separate deployment, configure the production environment variables and service credentials in the respective hosting platforms.

Do not copy the original production secrets into a downloaded copy of the project.

## 11. Development and Contribution

If you want to work on the project:

1. Fork the repository.
2. Clone your fork.
3. Create a separate feature branch.
4. Make your changes.
5. Test the frontend and backend.
6. Submit a pull request.

Keep changes focused and avoid committing credentials or generated build files.

## 12. License

Add a license file if you intend to distribute or allow reuse of this project. Until a license is included, do not assume that the source code is available for unrestricted reuse.

---

**Trip Planner**

Built with React, Java Spring Boot, MySQL, OpenStreetMap, and integrated travel services.
