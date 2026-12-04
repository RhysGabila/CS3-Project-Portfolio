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

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

---

### Class No. 2

**Class Name:** __________________________________

**Purpose:**  
__________________________________________________

#### Attributes

| Attribute | Description |
|---|---|
| | |
| | |
| | |
| | |

#### Methods

| Method Name | What does it do? |
|---|---|
| | |
| | |
| | |
| | |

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
