# 1. Full-stack Diagram:
For the front end, we utilized Thunkable for fast UI prototyping and React Native code compilation. The backend was provided by Google Firebase, handling user authentication, account creation, and data storage. Cloud functions deployed on Firebase served as a self created API by our group. External APIs include Google Maps API for embedding maps and Google Maps Places API for location search functionality.

```Mermaid
sequenceDiagram
    participant Frontend (Thunkable-Developed Application)
    participant Backend (Firebase Authentication and Database Service)

    Frontend->>Backend: Request Data
    Backend-->>Frontend: Respond with Data
```