# WORKSHEET 3

## UML Class Diagram, Design Explanation, and Approval

### 1. UML Class Diagram (Upload as Separate Image File)

Create your UML Class Diagram using an appropriate diagramming tool.

Your diagram should include:

- Class names
- Attributes
- Methods
- Relationships
- Appropriate UML notation
- Multiplicity/cardinality, where appropriate

---
<img width="1376" height="768" alt="65b725b6-147c-4241-985c-1c329d296f81" src="https://github.com/user-attachments/assets/113babc6-79e4-45c4-b159-6fb7aba7b6c7" />

### 2. Explain Your Class Diagram

#### A. Explain Your Classes

| Class | What does it represent? | Why is it needed? |
|---|---|---|
| Student | Represents a scholar undergoing the end-of-year clearance process. | Allows students to view their profile, track real-time sign-off progress across offices, and receive automated notifications about missing requirements. |
| FacultyStaff | Represents teachers and office personnel responsible for verifying student obligations | Enables staff to broadcast real-time office signing availability, flag lacking requirements with remarks, and digitally sign off on student clearances. |
| Advisor | Represents a section adviser overseeing a specific class | Provides section-level oversight so advisers can configure required offices on the interface, monitor section-wide progress, and grant final clearance approval. |
| Clearance | Represents a student's digital clearance record | Acts as the central digital checklist storing per-office sign-off statuses, lacking requirement remarks, and overall completion state. |

#### B. Explain Your Relationships

| Relationship | Explanation |
|---|---|
| Inheritance (Advisor --> FacultyStaff) | Advisor is a specialized subclass of FacultyStaff. It inherits standard staff attributes (staff_id, name, department_office, offices_available) and signing methods while adding section-specific oversight capabilities |
| Composition (Student 1 $\blacklozenge\!\!\!-\!\!\!-$ 1 Clearance) | Each Student strictly owns one Clearance record (1 to 1) for the school year. Because it is a composition relationship, the Clearance object cannot exist independently without the Student it belongs to. |
| Association (FacultyStaff 1..* $---$ 1..* Clearance) | Multiple FacultyStaff members interact with multiple student Clearance records (1..* to 1..*) to inspect obligations, log missing requirement remarks, and sign off on their respective offices. |
| Aggregation (Advisor 1 $\diamond\!\!\!-\!\!\!-$ 1..* Student) | One Advisor oversees a roster of one or more Student objects (1 to 1..*) within their advisory section, though students continue to exist independently in the school system. |

#### C. Overall Design Explanation

Explain briefly how your classes work together in your proposed system.
-In the PSHS-DRC Online Automated Clearance Tracker, each Student owns a digital Clearance checklist set up by their Advisor. FacultyStaff members update their office availability, flag missing requirements (which alert the Student), and sign off once obligations are settled. Once every office is cleared, the Advisor reviews the section's progress and grants final clearance approval.
