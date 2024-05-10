# 2. Database Schema:
```
{
  "unique_user_id": {
    "__scopeVariableInfo": {
      "scope": "",
      "variableName": ""
    },
    "lat": 0.0,
    "long": 0.0,
    "username": ""
  }
}
```
Our JSON schema isn't a traditional relational database schema, but it does represent structured data with relationships between different entities.

Users Table:

Columns:
- UID: Unique user ID
    - Latitude: User's latitude
    - Longitude: User's longitude
    - Username: User's chosen username
Relationships:
Each row in this table represents a user.
There is a one-to-one relationship between the unique_user_id and the user's data (latitude, longitude, and username).

Scope Variable Info Table:

Columns:
- Scope Variable Info Table:
    - Scope: Metadata scope
    - Variable Name: Name of the variable
Relationships:
Each row in this table represents metadata associated with a user's data.
There is a one-to-one relationship between the unique_user_id in the Users table and the variableName in this table, serving as a unique identifier for the user within a certain scope.