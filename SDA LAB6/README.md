# SDA-Lab06-Cohesion-Refactoring

**Student Name:** Areeba Taqdees Mir
**Roll Number:** 2025-SE-13
**Course:** Software Design & Architecture (BS Software Engineering, 3rd Semester)
**Topic:** Refactoring a "God Class" into High-Cohesion Modules (University Hostel & Mess Management System)

---

## Task 1: Cohesion Diagnosis & Grouping

### Step 1.1: Current Cohesion Level
`HostelSuperSystem` has **Coincidental Cohesion**, the weakest level on the Range of Cohesion.

### Step 1.2: Justification
The 8 operations (assigning rooms, cooking breakfast, electricity bills, gym cards, Wi-Fi repair, warden salary, fee receipts and ordering vegetables) have nothing in common except that someone dumped them into the same class. Because of this, a small change such as a new mess menu or a broken Wi-Fi router forces the whole class to be edited and re-tested, even though room allocation or salary code is unaffected. It is like a university having one single office where the same clerk cooks the food, repairs the Wi-Fi, pays salaries and issues gym cards: any problem stops everything, and nobody can be an expert at their job. Splitting the class into focused departments means each change touches only one small, related module.

### Step 1.3: High-Cohesion Groups

| New Class | Attributes | Operations | Cohesion Type | Why |
|---|---|---|---|---|
| **StudentAccommodation** | studentName, studentRollNo, roomNumber | assignRoomToStudent(), issueGymMembershipCard() | Informational | Both operations work on the same resident-student record. |
| **MessManagement** | breakfastMenu, vegetableStockKg | cookDailyBreakfast(), orderVegetablesFromMarket() | Informational | Both operations work on the same food data (menu and stock). |
| **FinanceAndBilling** | electricityUnitsUsed, feeAmountPaid, wardenMonthlyPay | generateElectricityBill(), printStudentFeeReceipt(), calculateWardenSalary() | Informational | All operations work on money and billing data. |
| **FacilityMaintenance** | wifiRouterStatus | repairBrokenWiFiRouter() | Functional | The whole class exists for one single task: maintaining facilities. |

All 8 operations and all 9 attributes are placed in exactly one class.

---

## Task 2: UML Class Diagram Refactoring

### Diagram A: Before Refactoring
![Diagram A - Before](diagrams/diagram_A_before.png)

### Diagram B: After Refactoring
![Diagram B - After](diagrams/diagram_B_after.png)

Associations (with multiplicity):
- `StudentAccommodation` 1 --- * `FinanceAndBilling` (a student is billed many times)
- `MessManagement` 1 --- * `FinanceAndBilling` (mess activity generates many charges)
- `FacilityMaintenance` 1 --- * `FinanceAndBilling` (facility usage is reported many times for billing)

---

## Task 3: Sequential Cohesion (Activity Diagram)

**Selected module:** `FinanceAndBilling` (generating the monthly student mess bill)

Flow: Record Student Daily Meal Attendance -> Calculate Total Meals Consumed -> Compute Monthly Mess Bill -> Print Fee Receipt

![Diagram C - Activity Diagram](diagrams/diagram_C_activity.png)

**Data hand-off:** `attendanceRecords[]` feeds into the meal calculation, `totalMeals` feeds into the bill computation, and `monthlyBill` feeds into the receipt printing. The output of each step is the direct input of the next.

---

## Reflection

High cohesion means every class has one clear job, so when a requirement changes I know exactly which class to open and the rest of the system stays untouched. It also makes testing easier because each small module can be tested on its own, instead of re-testing a giant class after every change. As a result, the software becomes simpler to understand, update and maintain, and several developers can work on different modules at the same time.
