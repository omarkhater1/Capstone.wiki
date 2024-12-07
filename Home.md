# Capstone
SEG 4910 Capstone Project 2024

# Members:
Omar Khater <br>
Lina Raji <br>
Hiba Idrissi

# Client:
name: Husam Khater <br>
Customer affiliation: Owner of FitLynk <br>
Customer email: husam.khater@gmail.com <br>

# Description and goals:
Help with the implementation of new features, including: <br>
Redesigning and implementing the datacards of services <br>
Redesign and implement the default facility profiles <br>
Integrating NFT/ crypto system into both the web and mobile versions of the app <br>
(And more to be confirmed).



---

# Fitlynk Project Wiki Summary - First Semester

## Team Contributions


| Member | Role      | Contributions             | Time spent |
|--------|-----------|---------------------------|------------|
| Omar   | Developer | Working on the RunMate App| 50 hours   |
| Lina   | Developer | Working on the Exercise App| 50 hours  |
| Hiba   | Developer | Working on the MyDiet App  | 50 hours  |

## Issues and Resolutions

During the first semester, we encountered several challenges:

1. **Time Zone Differences**: With our client based in Dubai and our team in Ottawa, scheduling meetings was challenging. We overcame this by setting a fixed biweekly meeting time that was feasible for all parties.

2. **Understanding Technical Aspects**: Initially, grasping the technicalities of a large and established project like Fitlynk was difficult. We addressed this by dividing the project into smaller, more manageable sections and focusing on one at a time.

3. **Progress Pace**: Our goal to start coding in the first semester wasn't achieved because the client prioritized a thorough product analysis, which involved creating multiple detailed reports. While this focus did slow our progress, we were pleased with the valuable insights gained during this learning-intensive process.

## Documents Produced

### Deliverable 1: Issue Identification
- **Report Description:** Each team member produced a report showcasing issues for the RunMate, Exercise, and Diet apps.
  - [Lina's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable1/FitlynkMyFitnessReport%20-%20Lina.pdf)
  - [Hiba's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable1/FitlynkMyFitnessReport-Hiba.pdf)
  - [Omar's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable1/FitlynkMyFitnessReport%20-%20Omar.pdf)

### Deliverable 2: User Experience Report
- **Report Description:** At this stage, each member of the team  decided to focus on one app and produced a user experience report for that app.
  - [Lina's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable2/FitlynkUserExperienceReport%20-%20Lina.pdf)
  - [Hiba's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable2/FitLynkUserExperienceReport_Hiba.pdf)
  - [Omar's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable2/FitLynkUserExperienceReport%20-%20Omar.pdf)

### Deliverable 3: Phases of Implementation
- **Report Description:** Phases of implementation for different aspects of the project.
  - [Lina's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable%203/FitLynk_phases_of_implementation%20_ExerciceApp.pdf)
  - [Hiba's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable%203/FitLynk_phases_of_implementation_myDietApp.pdf)
  - [Omar's Report](https://github.com/omarkhater1/Capstone/blob/main/Deliverable%203/D3_OmarKhater.pdf)




## First Semester Achievements

We produced 9 reports that the client requested in order to take us through the process of product analysis. We simultaneously created Figma designs and analyzed them thoroughly, conveying our thought processes and opinions to the client.  While we did not start the coding phase as planned, significant progress was made in understanding the project's scope, setting up necessary tools, and planning. This foundational work is crucial for the success of the subsequent phases.

## Plan for the Second Semester

Our plan is to start developing the planned implementations accordingly after winter exams, and we will continue working on the project throughout the summer as well as the next fall semester. We are doing this to guarantee a fully functional application that meets the client's expectations by the end of the fall semester

# FitLynk Project Wiki Summary - Second Semester

## October Change in Requirements
In October, the client decided to change the requirements of the project. The new focus was solely on the MyDiet application since the client wanted to push it to production as soon as possible. This change meant that our group was tasked with focusing exclusively on developing the MyDiet app.

## Team Effort, Integration, and Mob Programming
From October to December, our team worked very hard together to develop the MyDiet app, following the designs created during the first semester. Given the tight deadline, we opted for a mob programming strategy to collaboratively work on most of the key features and solve the majority of issues as a team. This approach ensured equal contribution from all members and allowed us to tackle challenges more efficiently.

A significant part of the work involved integrating the MyDiet app into the existing FitLynk system. This integration required careful consideration to ensure compatibility with other applications and features within FitLynk. However, the integration code could not be pushed to our personal GitHub repository because it included sensitive components and code for other parts of FitLynk, for which we did not have the client's permission to share. We adhered strictly to these guidelines to maintain confidentiality and respect the ownership of the overall system.

## Progress and Outcome
While the app is not yet 100% functional, the client understood the constraints of our tight deadline. Our primary goal was to develop as much of the app as possible before the code freeze, and we made significant progress in implementing key featureand tackling most issues

## Summary
Despite the challenges of a compressed timeline and changing project scope, our team successfully delivered a mostly functional version of the MyDiet app. This achievement reflects our dedication, teamwork, and adaptability to meet the client's new requirements and priorities.

# **Daily Calorie Calculation Documentation**

## **Introduction**

The **daily calorie calculation** in the MyDiet app is designed to provide users with personalized nutritional recommendations. It calculates the recommended daily calorie intake based on the user's Basal Metabolic Rate (BMR) and their chosen activity level. This document outlines the process, formula, and logic used for the calculation.

---

## **How the Calculation Works**

### 1. **Basal Metabolic Rate (BMR) Calculation**

The BMR is calculated using the **Harris-Benedict Equation**, which estimates the number of calories a person burns at rest to maintain basic bodily functions (e.g., breathing, circulation).

#### **Formula for BMR**:
- For **men**:
BMR = 88.362 + (13.397 × weight (kg)) + (4.799 × height (cm)) - (5.677 × age (years))
- For **women**:
BMR = 447.593 + (9.247 × weight (kg)) + (3.098 × height (cm)) - (4.330 × age (years))


---

### 2. **Activity Level Adjustment**

The calculated BMR is adjusted based on the user's **activity level**. This adjustment factors in calories burned during daily activities and exercise. The activity multipliers are as follows:

| **Activity Level**            | **Multiplier** |
|-------------------------------|----------------|
| Sedentary (little to no exercise) | `1.2`        |
| Lightly active (light exercise 1-3 days/week) | `1.375`    |
| Moderately active (exercise 3-5 days/week)   | `1.55`     |
| Very active (hard exercise 6-7 days/week)    | `1.725`    |
| Extra active (very hard exercise/physical job) | `1.9`      |

#### **Formula for Daily Calorie Needs**:


---

### 2. **Activity Level Adjustment**

The calculated BMR is adjusted based on the user's **activity level**. This adjustment factors in calories burned during daily activities and exercise. The activity multipliers are as follows:

| **Activity Level**            | **Multiplier** |
|-------------------------------|----------------|
| Sedentary (little to no exercise) | `1.2`        |
| Lightly active (light exercise 1-3 days/week) | `1.375`    |
| Moderately active (exercise 3-5 days/week)   | `1.55`     |
| Very active (hard exercise 6-7 days/week)    | `1.725`    |
| Extra active (very hard exercise/physical job) | `1.9`      |

#### **Formula for Daily Calorie Needs**:

Daily Calories = BMR × Activity Level Multiplier


---

### 3. **Input Data Requirements**

The following data is required from the user to calculate daily calorie needs:
- **Age**: In years (integer).
- **Gender**: Male or female.
- **Height**: In centimeters (integer).
- **Weight**: In kilograms (integer).
- **Activity Level**: User-selected option from the predefined levels.

---

### 4. **Example Calculation**

**Scenario:**
- **Gender**: Female  
- **Age**: 30 years  
- **Height**: 165 cm  
- **Weight**: 70 kg  
- **Activity Level**: Moderately active  

**Step 1: Calculate BMR**  

BMR = 447.593 + (9.247 × 70) + (3.098 × 165) - (4.330 × 30) BMR = 447.593 + 647.29 + 511.17 - 129.9 = 1476.153

**Step 2: Adjust for Activity Level**  
Daily Calories = 1476.153 × 1.55 = 2287.037 (rounded to 2287 kcal)


---

## **Implementation Details**

### **Backend Logic**
1. The app uses the Harris-Benedict equation implemented as a function in the backend.
2. The user's input data is validated before calculation.
3. Activity level multipliers are pre-defined constants in the application.

### **Frontend Integration**
- The calculated value is dynamically displayed in the **Daily Calorie Intake** section of the UI.
- If any input data is missing or invalid, the app prompts the user to provide the necessary details.

### **Error Handling**
- Invalid inputs (e.g., negative height or weight) are rejected with appropriate error messages.
- If data is incomplete, the calculation function is not triggered.

---

## **Testing the Calculation**

### **Unit Tests**
- Verify the accuracy of the BMR calculation for various input combinations.
- Test different activity levels to ensure correct adjustments.

### **Edge Case Testing**
- Handle extreme input values (e.g., unusually high or low height/weight).
- Verify proper behavior when inputs are missing or invalid.

### **Integration Tests**
- Ensure the calorie calculation integrates seamlessly with other app components, such as user profiles and diet plans.

---

## **Known Limitations**
- The Harris-Benedict equation provides an estimate and may not account for individual metabolic differences.
- Users must accurately input their data for reliable results.

---

## **Conclusion**

The daily calorie calculation is a cornerstone of the MyDiet app, offering personalized dietary recommendations based on scientific formulas. By integrating user inputs with the BMR and activity level adjustments, the app provides accurate and actionable insights to help users achieve their dietary goals.

