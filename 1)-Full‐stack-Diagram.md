# 1. Full-stack Diagram:
For the front end, we utilized Thunkable for fast UI prototyping and React Native code compilation. The backend was provided by Google Firebase, handling user authentication, account creation, and data storage. Cloud functions deployed on Firebase served as a self created API by our group. External APIs include Google Maps API for embedding maps and Google Maps Places API for location search functionality.


```mermaid
graph TD;
    A[Start] --> B[Frontend]
    B --> C[Sign Up]
    C --> D{Email Verified?}
    D -->|Yes| E[Login]
    E --> F{First Login?}
    F -->|Yes| G[Set Username]
    G --> H{Username Unique?}
    H -->|No| G
    H -->|Yes| I[Home Screen]
    I --> J{Get Location Permission}
    J -->|Yes| K[Display Map]
    K --> L{Config Selection}
    L -->|1: Friend| M[Fetch Friend's Location]
    M --> N[Calculate Midpoint]
    N --> O[Display Midpoint on Map]
    L -->|2: Address| P[Fetch Address Coordinates]
    P --> N
    L -->|3: Place to User| Q[Fetch Place and Friend Coordinates]
    Q --> N
    L -->|4: Place to Place| R[Fetch Both Place Coordinates]
    R --> N
    O --> S{Search Nearby Places?}
    S -->|Yes| T[Display Nearby Places]
    S -->|No| I
    T --> I
```