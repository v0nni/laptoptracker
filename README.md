# Laptop & Asset Tracker (Salesforce)

## Overview
This is a Salesforce-based Employee Laptop & Asset Tracker.  
It manages company-owned laptops and other IT assets, tracking assignments, returns, and conditions.  
<img width="536" height="424" alt="laptopTracker" src="https://github.com/user-attachments/assets/27b1e6b6-376e-4dfa-af85-7c7db3eeb88b" />


It demonstrates practical Salesforce skills:
- Data modeling with **custom & standard objects**
- Lookup relationships and junction objects
- Validation rules
- Workflow automation via Flows
- Reporting & dashboards

---

## **Objects & Relationships**

### Employee (custom object)
- Name
- Department
- Location
- Related Asset Assignments

### Asset (standard object)
- Name / Serial Number / Model
- Status: Available, In Use, Repair, Retired
- Related Asset Assignments

### Asset Assignment (junction object)
- Lookup to Employee
- Lookup to Asset
- Assigned Date
- Returned Date
- Condition on Return: Good, Minor Wear, Damaged, Needs Repair, Lost

> Each record represents an instance of an asset assigned to an employee.

---

## **Key Features**

1. **Assign Laptop to Employee**
   - Creates an Asset Assignment record
   - Sets Asset Status = In Use

2. **Return Laptop**
   - Fill Returned Date
   - Select Condition on Return
   - Optional: Asset Status updates automatically (Damaged → Repair, Lost → Retired)

3. **Validation Rules**
   - Prevent assigning a laptop that is already in use
   - Require Condition on Return if returning an asset

4. **Tracking & History**
   - Track who has/had each asset
   - Keep full assignment history for audits

5. **Reports & Dashboards**
   - Assets by Status
   - Overdue returns
   - Damaged/lost assets trends

---

## **Optional Enhancements**
- Flow-based assignment screens
- Email alerts for overdue returns or damaged assets
- Employee portal via Experience Cloud
- Integration with HR or IT systems

---

## **Visual Diagram**

<img width="536" height="424" alt="laptopSchema" src="https://github.com/user-attachments/assets/e72363d4-d396-4276-bfa4-62cca0b2a291" />

---

## **How to Reproduce**
1. Create the three objects: Employee (custom), Asset (standard), Asset Assignment (junction)  
2. Add fields as described  
3. Add lookup relationships from Asset Assignment to Employee & Asset  
4. Create validation rules and flows  
5. Build reports and dashboards
6. (Optional) Add automation for status updates based on Condition on Return

---

## **Screenshots**
Include screenshots of:
- Page layouts
- Sample Asset Assignment record
- Report or dashboard
