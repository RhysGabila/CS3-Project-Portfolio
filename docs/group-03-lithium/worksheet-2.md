# WORKSHEET 2
## Identify Objects, Classes, and Relationships

**Instructions:** Use the process and proposed system from Worksheet 1 to complete this worksheet.

---

## Part 1. Identify the Objects

Identify the important people, things, records, transactions, or concepts that your proposed system needs to represent.

**Guide Question:**

If you were going to create a program for this process, what things would the program need to represent?

| No. | Object | Description |
|:---:|---|---|
| 1 |Clearance| What is updated and edited through other objects.|
| 2 | Student|Views the clearance whether they are cleared or not. |
| 3 | Faculty/Staff |Updates the clearance if the students are cleared or not. If not yet cleared, they give a remark to the students. |
| 4 | Advisor | Updates clearance for students and controls interface on required offices or units. |
| 5 | | |
| 6 | | |
| 7 | | |
| 8 | | |
| 9 | | |
| 10 | | |

### Object Evaluation

For each identified object, ask:

- Does it play an important role in the process?
- Does it contain information?
- Does it perform an action?
- Does it interact with another object?
- Does the proposed system need to keep track of it?

**Reminder:** Remove objects that are not necessary for your proposed system.

---

## Part 2. Analyze Object Interactions

Determine how your identified objects interact with one another.

**Example:** `Student → submits → Request`

| No. | Object 1 | Interacts | Object 2 |
|:---:|---|---|---|
| 1 |Student |Views |Clearance |
| 2 |Faculty/Staff |Updates & edits |Clearance |
| 3 |Advisor |Updates & controls interface |Clearance |
| 4 |Faculty/Staff |Notifies/updates |Student |
| 5 | | | |
| 6 | | | |
| 7 | | | |
| 8 | | | |

---

## Part 3. Identify Possible Classes

Determine which objects can become classes in your proposed system.

Not every object needs to become a class. Choose only the objects that are important to your proposed system.

| No. | Class | What does it represent? |
|:---:|---|---|
| 1 |Student |The person trying to accomplish the clearance |
| 2 |Faculty & Staff |The people signing the clearance to help Student accomplish it |
| 3 |Advisor |The person that signs and monitors the clearance of the Student |
| 4 |Clearance |What the Student is trying to accomplish and what the Faculty & Staff signs |
| 5 | | |

---

## Part 4. Class Analysis

Analyze the attributes and methods of each identified class.

### Class No. 1

**Class Name:** _____________________Student_____________

**Purpose:**  Represents a student using the system to monitor clearance progress and missing requirements.
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| Student id | - Unique identification number of the student. |
| Name | - Full name of the student. |
| Section | - Year level & section of the student. |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| display_info(): | - Displays student profile details. |
| view_clearance(): | - Displays current clearance status across all offices. |
| receive_notificiation(): | - Alerts students about missing requirements. |
| | |

---

### Class No. 2

**Class Name:** _________________Faculty/Staff________________

**Purpose:**  Represents office staff/teachers responsible for checking requirements and signing clearances.
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| staff_id | - Unique employee ID. |
| Name |  - Name of faculty/staff member.|
| Department_office | - Department of the office member. |
| offices_available | - Boolean flag indicating if office is open/available. |

#### Methods

| Method Name | What does it do? |
|---|---|
| update_office_status(): | - Toggles office availability/queue status. |
| sign_clearance(): | - Marks a specific student’s clearance as cleared. |
| add_missing_requirements(): | - Flags missing items/remarks for a student. |
|  |  |

---

### Class No. 3

**Class Name:** _________________Advisor________________

**Purpose:**  Represents a section adviser who oversees class-wide clearance progress, verifies final submissions, and manages required office checklists.
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| advisory_section | - The specific grade and section handled by the adviser. |
| section_student_list |  - List of student objects under the adviser's section. |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| review_section_clearance(): | - Displays an overview of which students in the advisory section are cleared or still pending. |
| verify_final_clearance(): | - Confirms all required office sign-offs are complete and approves the student's final clearance. |
| configure_required_offices(): | - Sets or updates the list of offices/units required on the clearance interface. |
|  |  |

---

### Class No. 4

**Class Name:** _________________Clearance________________

**Purpose:**  Represents a student's digital clearance record containing office sign-offs, missing requirements, and overall completion status.
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| clearance_id | - Unique identifier for the student's clearance record. |
| Student_id |  - Links the clearance record to a specific student. |
| Office_signoffs | - Dictionary/list tracking each required office and whether it is cleared. |
| Missing_requirements | - List of lacking requirements or remarks added by faculty/staff. |
| is_fully_cleared | - Boolean flag indicating whether all required offices have signed off. |

#### Methods

| Method Name | What does it do? |
|---|---|
| update_office_status(): | - Marks a specific office as cleared or not cleared on the record. |
| add_remark(): | - Appends a missing requirement or note from a faculty/staff member. |
| check_completion(): | - Checks if all required offices are cleared and updates “is_fully_cleared”. |
|  |  |

---

**Additional Classes:** Add another copy of the Class Analysis section for each additional class you identify.

**Reminder:** Keep your project simple. Avoid creating unnecessary classes.

---

## Part 5. Identify Class Relationships

Determine how your identified classes are related to one another.

| No. | Class 1 | Relationship | Class 2 | Why are they related? |
|:---:|---|---|---|---|
| 1 | Advisor | Inheritance | 
Faculty/Staff | Advisor is a specialized type of Faculty/Staff that shares staff credentials and clearance-signing abilities while adding section-level monitoring and interface controls |
| 2 |Student | Composition | Clearance | Each Student owns a dedicated Clearance record for the school year; the clearance record has no standalone purpose without the student it belongs to. |
| 3 | Faculty/Staff | Association | Clearance | Faculty/Staff members interact with a student's Clearance to check requirements, add remarks, and sign off on their respective offices. |
| 4 | Advisor | Aggregation | Student | An Advisor manages a group/roster of Student objects belonging to their section, though those students exist independently in the school system. |
| 5 | | | | |
| 6 | | | | |

### Relationship Types

| Relationship | Description |
|---|---|
| **Association** | Two classes interact with one another. |
| **Aggregation** | One class groups or contains objects that can exist independently. |
| **Composition** | One class strongly owns another object. |
| **Inheritance** | One class is a specialized version of another class. |

**Reminder:** Use only the relationship types that make sense for your proposed system. Not all relationship types are required.
