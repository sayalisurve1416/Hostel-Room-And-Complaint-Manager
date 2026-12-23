# Day 01

## 1. Candidate Classes

| Sr. No. | Class Name | Description |
|---|---|---|
| 1 | Admin | Manages students, rooms and complaints. |
| 2 | Student | Stores student details. |
| 3 | Room | Stores hostel room details. |
| 4 | Allocation | Manages room allocation and release. |
| 5 | Complaint | Stores student complaints. |

## 2. Main Workflow

1. Start the system.
2. Admin logs in.
3. Admin opens the dashboard.
4. Admin selects an operation.
5. Admin manages students, rooms, allocations or complaints.
6. System saves or updates the database.
7. Admin returns to the dashboard.
8. Admin logs out.
9. End.

## 3. Workflow Diagram

```text
START
  |
Admin Login
  |
Dashboard
  |
Select Operation
  |
  +-- Student Management
  +-- Room Management
  +-- Room Allocation
  +-- Complaint Management
  |
Save/Update Data
  |
Database
  |
Back to Dashboard
  |
Logout
  |
END
```

## Conclusion

Candidate classes and the main workflow have been identified.

#  Day 02

## Task: Define Business Rules

### Student Rules
1. Every student must have a unique student ID.
2. Student name and contact details must be provided.
3. Duplicate student records should not be allowed.

### Room Rules
1. Every room must have a unique room number.
2. Every room must have a defined capacity.
3. A room cannot exceed its capacity.
4. Room availability must be updated after allocation or release.

### Allocation Rules
1. Only registered students can be allocated rooms.
2. Only available rooms can be allocated.
3. A student cannot have multiple active room allocations.
4. Releasing a room must update its availability.

### Complaint Rules
1. Every complaint must belong to a registered student.
2. Complaint description is mandatory.
3. New complaints must have Pending status.
4. Complaint status can be Pending, In Progress or Resolved.

### Admin Rules
1. Only an authorized admin can manage records.
2. Entered information must be valid.
3. Changes must be saved in the database.

## Conclusion

Business rules have been identified for the project.

# Day 03 – Use Cases and Scope

### Task: Describe Valid and Invalid Flows for the Primary Operation

**Primary Operation:** Student Room Allocation

### 1. Valid Flow

1. Admin logs into the system.
2. Admin selects a registered student.
3. System checks the student details.
4. Admin selects an available room.
5. System checks room capacity.
6. System verifies that the student does not already have an active room allocation.
7. Admin confirms the allocation.
8. System saves the allocation details.
9. Room occupancy is updated.
10. System displays a successful allocation message.

### 2. Invalid Flows

**Case 1: Student Not Found**
- Admin enters an invalid student ID.
- System cannot find the student.
- System displays "Student not found."
- Allocation is not performed.

**Case 2: Room Not Available**
- Admin selects a full or unavailable room.
- System checks room availability.
- System displays "Room is not available."
- Allocation is not performed.

**Case 3: Duplicate Allocation**
- Admin selects a student who already has an active room.
- System detects the existing allocation.
- System displays "Student already has an active room allocation."
- Duplicate allocation is prevented.

**Case 4: Invalid Student Details**
- Required student information is missing.
- System displays a validation message.
- Admin must correct the information.

### Conclusion

Valid and invalid flows for the student room allocation operation have been identified.
