### Welcome to the AI_Powered_Physics_LMS wiki!

# Business Requirement
The AI-powered Physics learning management system provides an interactive platform for secondary and high school Physics students to learn effectively, thereby improving their understanding and engagement. It also provides a platform for teachers to track students progress, assess their learning outcomes, and generate questions for student assessment.
---
# Use cases

## UC1: User Creates an Account or Logs In

### Functional Requirements
- The system shall allow a new user to register using email and password.
- The system shall validate email format and enforce password complexity rules.
- The system shall allow existing users to log in with correct credentials.
- The system shall display appropriate error messages for invalid login attempts.
- (Future) The system shall support subscription-based access with payment integration.
- The system shall allow users to reset their password via email verification.

### Non-Functional Requirements
- Login and registration should complete in under 2 seconds.
- User data (including passwords) must be encrypted and stored securely.
- The system must be available 99.5% of the time for login operations.
- Support for both desktop and mobile login interfaces.
---
## UC2: User Chooses Level (Secondary School or High School) Module → Chapter → Topic → Content

### UC2A: Browsing and viewing lessons

### Functional Requirements

- The system shall display a list of modules available to the user.
- The system shall display chapters within the selected module.
- The system shall display topics within the selected chapter.
- The system shall render topic content, including text, equations, and images.
- The system shall include worked examples in each topic.
- (Future) The system may include audio/voice-over explanations for each topic.
---
### UC2B: Answering quizzes with feedback
### Functional Requirements
- For the last topic in each chapter, the system will present:
   - Present MCQ questions with immediate correct/incorrect feedback and a short explanation.
   - Present free-response questions (short or numerical answers), with multiple parts per question.
   - Provide immediate feedback and explanation after each part.

### Non-Functional Requirements for UC2
- Content should load in under 3 seconds for each topic.
- The interface should be intuitive enough for a first-time user to navigate without help.
- The system should support rendering LaTeX/MathJax for equations.
- Question feedback should appear instantly after submission.
---
## UC3: Admin Panel to Add/Edit/Delete Lessons or Quizzes

### Functional Requirements
- The system shall allow admin login with special credentials.
- The system shall allow admins to create, update, and delete modules, chapters, and topics.
- The system shall allow admins to upload text, images, equations, and quiz questions.
- The system shall allow admins to preview content before publishing.
- The system shall allow admins to manage question banks (MCQs and free-response questions).

### Non-Functional Requirements

- Only authorized admin accounts can access the admin panel.
- Admin changes should be reflected to all users within 10 seconds.
- Admin interface should be responsive and work on various screen sizes.
---

## UC4: Student Dashboard to View Progress and Analytics

### Functional Requirements
- The system shall display progress per module, chapter, and topic.
- The system shall show quiz scores and time spent per topic.
- (Future) The system may visualize analytics (charts showing performance trends).
- The system shall allow users to filter or sort progress data.

### Non-Functional Requirements
- Dashboard should load within 3 seconds.
- Data visualization should be clear and easily understandable.
- Dashboard should be accessible from both desktop and mobile devices.






