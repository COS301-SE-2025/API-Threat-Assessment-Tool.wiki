
Manage APIs Page
Overview
The Manage APIs page is a core component of the API Threat Assessment Tool (AT-AT), a COS301 Capstone Project developed in 2025. This page allows users to manage their APIs by viewing, adding, editing, and deleting API entries. It also supports importing API specifications via file upload, ensuring users can efficiently manage their API inventory for threat assessment.

The page is accessible at the route /manage-apis and is part of the authenticated user dashboard. It integrates with the application's theme context (light/dark mode) and authentication system.

Features
1. API List
Displays a table of all APIs with the following columns:

Name: The name of the API.

Base URL: The base URL of the API.

Description: A brief description of the API.

Last Scanned: The date of the last threat assessment scan (or "Never" if not scanned).

Status: The API's status (Active/Inactive).

Actions: Buttons to edit or delete the API.

If no APIs are present, a message "No APIs found. Add your first API to get started." is displayed.

2. Add/Edit API
Users can add a new API or edit an existing one using a modal form.

Fields:

API Name (required): The name of the API.

Base URL (required): The base URL of the API.

Description (optional): A description of the API.

Status (dropdown): Active or Inactive (defaults to Active).

The modal includes "Cancel" and "Save" buttons to discard or save changes.

3. File Upload for API Specification
Introduced on May 27, 2025: Users can upload a JSON file containing an API specification to automatically add an API.

Supported Format: JSON file with at least name and baseUrl fields. Optional fields: description, status.

Example File:

json
{
  "name": "Test API",
  "baseUrl": "https://api.test.com",
  "description": "A test API for demonstration",
  "status": "Active"
}
Behavior:

The file is read using the FileReader API.

Required fields (name, baseUrl) are validated.

On successful upload, the API is added to the list, and the "Save" button is disabled with the text "API Added".

Feedback is displayed below the API list (green for success, red for errors).

4. Delete API
Users can delete an API by clicking the "Delete" button in the table.

A confirmation modal prompts the user to confirm the deletion, ensuring accidental deletions are prevented.

5. Navigation and User Info
Navigation Bar:

Links to Home, Dashboard, Public Templates, and Settings pages.

Styled with a background, hover effects, and an active state indicator.

User Info:

Displays a greeting ("Welcome back, [User Name]") and the user's initials in an avatar.

Includes a "Logout" button and a theme toggle button (sun/moon icon).

Usage Instructions
Access the Page:

Log in to the AT-AT application.

Navigate to /manage-apis via the navigation bar by clicking "Manage APIs".

View APIs:

The table displays all existing APIs.

Use the "Edit" or "Delete" buttons to modify or remove an API.

Add a New API:

Click the "+ Add API" button to open the modal.

Fill in the required fields (API Name, Base URL) and optional fields (Description, Status).

Click "Save" to add the API, or "Cancel" to discard changes.

Import API via File:

In the "Add New API" modal, use the "Upload API Spec File (JSON)" field to select a JSON file.

Ensure the file contains at least name and baseUrl fields.

After uploading, a success message appears, and the API is added to the list. The "Save" button will be disabled to prevent duplicate entries.

If there’s an error (e.g., invalid JSON, missing fields), an error message will appear.

Edit an API:

Click "Edit" on an API in the table.

Update the fields in the modal and click "Save".

Delete an API:

Click "Delete" on an API in the table.

Confirm the deletion in the modal by clicking "Delete", or click "Cancel" to abort.

Toggle Theme:

Use the theme toggle button (sun/moon icon) in the header to switch between light and dark mode.

Technical Details
Component Structure
File: ManageAPIs.js

Dependencies:

React, React Router (Link, useNavigate, useLocation)

ThemeContext for dark mode toggle

AuthContext for user authentication

State:

apis: Array of API objects.

isModalOpen: Boolean to show/hide the add/edit modal.

currentApi: Object for the API being added/edited.

isDeleteConfirmOpen: Boolean for the delete confirmation modal.

apiToDelete: Object for the API to delete.

uploadMessage: String for file upload feedback.

isFileUploaded: Boolean to track if a file was uploaded.

Styling
File: ManageAPIs.css

Key Styles:

.manage-apis-header: Flex layout with a shadow, background, and border.

.manage-apis-nav: Navigation bar with background, rounded corners, and hover effects (background: #8a63d2, transform on hover).

.api-table: Responsive table with alternating row styles and hover effects on action buttons.

.modal-overlay and .modal-content: Centered modal with dark mode support.

.user-info: Displays user avatar and details with theme-aware colors.

File Upload Feature
Implementation:

Uses the FileReader API to read the uploaded file as text.

Parses the content as JSON and validates required fields.

Adds the parsed API to the apis state array.

Error Handling:

Handles invalid JSON, missing fields, and file read errors with user-friendly messages.

Screenshots
(Screenshots would typically be added here in a real wiki. For now, imagine a screenshot of the Manage APIs page showing the table, modal with file upload, and navigation bar in both light and dark modes.)

Future Improvements
Support for YAML file uploads in addition to JSON.

Validation for Base URL format (e.g., using a regex).

Bulk import of multiple APIs from a single file.

Integration with a backend to persist API data.

Last Updated
May 27, 2025, 08:25 PM SAST