# Day 01

## Task: Identify Data Fields and Required/Unique Fields

### 1. Students

| Field | Required | Unique |
|---|---|---|
| student_id | Yes | Yes |
| name | Yes | No |
| email | Yes | Yes |
| phone | Yes | No |
| course | Yes | No |
| address | No | No |

### 2. Rooms

| Field | Required | Unique |
|---|---|---|
| room_id | Yes | Yes |
| room_number | Yes | Yes |
| capacity | Yes | No |
| occupied | Yes | No |
| status | Yes | No |

### 3. Allocations

| Field | Required | Unique |
|---|---|---|
| allocation_id | Yes | Yes |
| student_id | Yes | No |
| room_id | Yes | No |
| allocation_date | Yes | No |
| release_date | No | No |
| status | Yes | No |

### 4. Complaints

| Field | Required | Unique |
|---|---|---|
| complaint_id | Yes | Yes |
| student_id | Yes | No |
| description | Yes | No |
| complaint_date | Yes | No |
| status | Yes | No |

## Conclusion

Data fields and their required and unique properties have been identified.


#  Day 02

## Task: Prepare Data Dictionary

### 1. Students Table

| Field | Data Type | Description |
|---|---|---|
| student_id | INTEGER | Primary key |
| name | VARCHAR(100) | Student name |
| email | VARCHAR(100) | Student email |
| phone | VARCHAR(15) | Contact number |
| course | VARCHAR(100) | Student course |
| address | TEXT | Student address |

### 2. Rooms Table

| Field | Data Type | Description |
|---|---|---|
| room_id | INTEGER | Primary key |
| room_number | VARCHAR(20) | Unique room number |
| capacity | INTEGER | Maximum capacity |
| occupied | INTEGER | Current occupancy |
| status | VARCHAR(20) | Room availability |

### 3. Allocations Table

| Field | Data Type | Description |
|---|---|---|
| allocation_id | INTEGER | Primary key |
| student_id | INTEGER | Foreign key referencing Students |
| room_id | INTEGER | Foreign key referencing Rooms |
| allocation_date | DATE | Allocation date |
| release_date | DATE | Release date |
| status | VARCHAR(20) | Allocation status |

### 4. Complaints Table

| Field | Data Type | Description |
|---|---|---|
| complaint_id | INTEGER | Primary key |
| student_id | INTEGER | Foreign key referencing Students |
| description | TEXT | Complaint details |
| complaint_date | DATE | Complaint date |
| status | VARCHAR(20) | Complaint status |

## Conclusion

The data dictionary defines the fields, data types and descriptions required for the database.
