# Acceptance Criteria – AI-Based Plant Disease Prediction System

## US-01: Farmer Registration
- **Given** the farmer is on the registration page.
- **When** valid details are entered.
- **Then** the system should create a new farmer account.

## US-02: Farmer Login
- **Given** the farmer has a registered account.
- **When** correct login details are entered.
- **Then** the farmer should be logged in successfully.

## US-03: Upload Plant Image
- **Given** the farmer is logged in.
- **When** the farmer uploads a valid plant leaf image.
- **Then** the system should accept and display the uploaded image.

## US-04: Predict Plant Disease
- **Given** a valid plant leaf image is uploaded.
- **When** the farmer clicks on the Predict button.
- **Then** the AI model should analyze the image and predict the possible plant disease.

## US-05: View Prediction Results
- **Given** the AI model has analyzed the plant image.
- **When** the prediction process is completed.
- **Then** the system should display the predicted disease name and confidence score, if available.

## US-06: Get Treatment Suggestions
- **Given** the plant disease has been identified.
- **When** the farmer opens the treatment suggestions.
- **Then** the system should display disease prevention and treatment information.

## US-07: Manage Users
- **Given** the administrator is logged in.
- **When** the administrator opens user management.
- **Then** the system should display farmer account details and allow user management.

## US-08: Manage Disease Information
- **Given** the administrator is logged in.
- **When** valid disease information is added or updated.
- **Then** the system should save the updated disease information.

## US-09: Verify Disease Information
- **Given** the agricultural expert is logged in.
- **When** the expert reviews disease information.
- **Then** the system should allow the expert to verify the information and treatment suggestions.

## US-10: View Prediction Reports
- **Given** the agricultural expert is logged in.
- **When** the expert opens prediction reports.
- **Then** the system should display plant disease prediction details.

## US-11: Train AI Model
- **Given** the plant disease image dataset is available.
- **When** the developer trains the AI model.
- **Then** the model should learn disease patterns and generate prediction results.

## US-12: Maintain System
- **Given** the system is running.
- **When** the developer updates or fixes the system.
- **Then** the system should work properly with improved performance.

## Conclusion
Acceptance criteria define the expected results of each feature in the AI-Based Plant Disease Prediction System. They help ensure that the system meets the requirements of farmers, administrators, agricultural experts, and developers.
