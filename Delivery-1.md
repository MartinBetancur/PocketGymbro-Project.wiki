# Delivery 1
## 1.1 Purpose:
- The purpose of Pocket Gym Bro is to provide users with a comprehensive tool to improve their health and well-being through exercise, nutrition and physical therapy. The app is designed to be accessible and customizable for users of all experience levels, from beginners to seasoned athletes. With the help of artificial intelligence, Pocket Gym Bro offers personalized training routines, healthy meal plans and rehabilitation exercises, all in one place. The purpose is to help users achieve their fitness goals effectively and sustainably, while promoting an active and healthy lifestyle. 
## 1.2 Scope:
- The software product under consideration is Pocket GymBro it’s a sport app.
- Pocket GymBro is a mobile application designed to provide users with a comprehensive health and wellness experience. It offers functionalities related to exercise, nutrition, and physical therapy, all driven by artificial intelligence. 
- The Pocket GymBro application allows users to create personalized profiles and set fitness goals. It provides customized workout routines tailored to users' goals and experience levels. Additionally, it offers healthy and balanced meal plans as well as guided rehabilitation exercises to prevent injuries and improve muscle recovery. The main objective of Pocket GymBro is to help users achieve their fitness goals effectively and sustainably, promoting an active and healthy lifestyle. 
## 1.3.1 Product perspective: 
- The app runs in latest version of the browser related to windows, linux and mac.
## 1.3.2. Product functions:
- **Customized Workout Plans:** 
- Users can create personalized workout plans tailored to their fitness goals, experience level, and preferences. 
- The app suggests exercises and routines based on user input and provides options for customization. 
- **Nutritional Guidance:**

- Pocket GymBro offers nutritional guidance by providing meal plans, recipes, and dietary recommendations.
- Users can track their daily calorie intake, macronutrient distribution, and water consumption to support their fitness goals. 
- **Exercise Library:**

- The app includes a comprehensive library of exercises categorized by muscle group, equipment, and difficulty level. 
- Users can explore instructional videos, step-by-step guides, and tips for proper form and technique. 
- **Progress Tracking:**

- Pocket GymBro enables users to track their fitness progress over time, including workout history, measurements, and achievements. 
- Users can set and monitor specific goals, such as weight loss, muscle gain, or improved endurance, and receive visual feedback on their progress. 
- **Virtual Coaching: **

- Pocket GymBro provides virtual coaching and support through AI-powered assistants. 
- Users can receive personalized recommendations, motivational messages, and feedback on their workouts and nutrition choices.

- **Rehabilitation Exercises:**
- Pocket GymBro offers guided rehabilitation exercises for users recovering from injuries or undergoing physical therapy.
- Users can access tailored programs designed to improve mobility, strength, and flexibility while reducing the risk of re-injury. 
## 1.3.3. User characteristics 
- Educational Level: Users may have a wide range of educational backgrounds, from those with basic literacy to highly educated individuals. The application should be designed with clear and concise language to ensure accessibility for users with varying levels of education. 

Experience: Users may vary in their experience with fitness and exercise routines. Some users may be novices, with little to no experience in structured workouts, while others may be experienced gym-goers or athletes. Pocket GymBro should cater to users of all experience levels by offering beginner-friendly guidance as well as advanced workout options. 

Disabilities: Consideration should be given to users with disabilities that may affect their ability to use the application effectively. This includes visual impairments, motor disabilities, and hearing impairments. Features such as screen reader compatibility, customizable font sizes, and voice-guided workouts can enhance accessibility for users with disabilities. Also if that disabilities are fisical they can ask to AI to have even more personalized expirience 

Technical Expertise: Users may exhibit varying levels of technical proficiency not only in navigating mobile applications but also in executing exercise routines. While some users may be well-versed in using fitness apps and performing complex workout routines, others may have limited experience with both technology and exercise. For instance, seasoned gym-goers might be accustomed to tracking their workouts using specialized equipment and apps, whereas beginners may find it challenging to navigate exercise instructions and track their progress effectively. 

 

Pocket GymBro should prioritize simplicity and ease of use not only in terms of app navigation but also in guiding users through exercise routines. This entails providing clear and concise instructions, intuitive user interfaces, and interactive features to assist users in performing exercises correctly. Additionally, the app should offer tailored guidance and support for users at different fitness levels, from beginners who require basic instructions and demonstrations to advanced users who seek more challenging workouts. 

## 1.3.4. Limitations:
- Considering user safety, we must implement age limitations to prevent children from potentially harming themselves by following the workout routines provided on our website. 

## 3.2. Functions:
- Link: https://docs.google.com/spreadsheets/d/1Pjbg-3D_Xx9oo46Vma0VaUsDW8V8OGgOQug0zXFEUDQ/edit?usp=sharing
## 3.3. Usability requirements:

- **Effectiveness:** 

 

Objective: Users should be able to complete common tasks related to exercise, nutrition, and physical therapy accurately and successfully. 

Measurement: The percentage of users who can complete a workout routine or meal planning task without errors or assistance within a specified time frame. 

Target: Achieve a success rate of at least 90% for common tasks. 

- **Efficiency:** 

 

Objective: Users should be able to accomplish tasks with minimal effort and in a reasonable amount of time. 

Measurement: The average time taken by users to navigate through different sections of the app, such as selecting a workout, tracking meals, or accessing exercise tutorials. 

Target: Ensure that the average task completion time is less than 60 seconds for routine tasks. 

- **Satisfaction:** 

 

Objective: Users should find the app enjoyable and pleasant to use, leading to higher user satisfaction. 

Measurement: User satisfaction surveys or ratings collected periodically from users after they have used the app. 

Target: Maintain a satisfaction rating of at least 4 out of 5 stars in user feedback. 

- **Learnability:** 

 

Objective: Users should be able to quickly learn how to use the app without extensive training or prior experience. 

Measurement: The time it takes for new users to perform basic tasks independently after their first interaction with the app. 

Target: Ensure that new users can complete basic tasks within 5 minutes of using the app for the first time. 
- **Error Rate Reduction:** 

 

Objective: Minimize user errors and provide clear guidance to recover from mistakes. 

Measurement: The frequency of user errors during task completion, such as selecting incorrect exercises or inputting incorrect meal information. 

Target: Maintain an error rate of less than 5% for common tasks and ensure that error messages are provided with clear instructions for correction.


## 3.4. Performance requirements:

As our website is designed for individual users rather than a company, the number of users and terminals would essentially be the same. Researching what would be an ideal capacity for small websites, considering this, we could determine that a capacity of 1,001-10K people could be optimal. Of course, this is subject to monitoring the growth of the website, and if necessary, we could increase its capacity. 

Considering the integration with the ChatGPT API, we have defined a maximum number of characters for workout recommendations, changes, or the creation of routines. With this information in mind, as a cost-saving measure, we aim to set a limit of 2000 characters. This not only enhances the overall performance of the website but also assists in reducing costs associated with the usage of the API. 

As a requirement, page load time is something we view delicately. Our website aims to enhance the physical health of individuals. With this in mind, we must prevent people from giving up on workout routines due to slow responsiveness. Considering that one of the reasons could be the website's slow response, we have decided that our website should respond swiftly. 

Overall weight, taking into account the previous requirement and the fact that our website will render images, we need to consider its weight. Recognizing that the page will take longer to load if the images or files are too heavy. 

The web application must be scalable to support a minimum of 5,000 user accounts with

## **3.5 Logical database requirements:**

a) Types of information used by various functions: 

 

User profiles: Including personal information, fitness goals, and exercise preferences. 

Exercise routines: Details of workout plans, including exercises, sets, reps, and rest intervals. 

Nutritional data: Information on food items, macronutrient content, and meal plans. 

Physical therapy exercises: Descriptions of rehabilitation exercises, duration, and intensity levels. 

Progress tracking: Records of user's workout history, nutritional intake, and rehabilitation progress. 

 

b) Frequency of use: 

 

User profiles: Frequently accessed during login and when updating personal information. 

Exercise routines: Accessed regularly when users select or modify workout plans. 

Nutritional data: Accessed daily for meal planning and tracking. 

Physical therapy exercises: Accessed as needed during rehabilitation sessions. 

5. Progress tracking: Accessed regularly to monitor fitness progress and adjust goals. 

 

c) Accessing capabilities: 

 

CRUD operations (Create, Read, Update, Delete) for user profiles, exercise routines, nutritional data, physical therapy exercises, and progress tracking. 

Search functionality to retrieve specific records, such as exercises or food items. 

Filtering options to narrow down results based on criteria like workout intensity or meal category. 

 

d) Data entities and their relationships: 

 

User profiles are associated with exercise routines, nutritional data, physical therapy exercises, and progress tracking records. 

Exercise routines contain multiple exercises, each linked to specific muscle groups and workout plans. 

Nutritional data includes food items categorized by type, such as proteins, carbohydrates, and fats. 

Physical therapy exercises are related to specific injury types or rehabilitation programs. 

Progress tracking records are linked to user profiles and contain timestamps for each activity. 

 

e) Integrity constraints: 

 

User profiles require unique identifiers (e.g., email addresses) to ensure data integrity. 

Exercise routines must adhere to predefined templates to maintain consistency and effectiveness. 

Nutritional data should be verified against established nutrition databases to ensure accuracy. 

Physical therapy exercises need to comply with rehabilitation guidelines and safety protocols. 

Progress tracking records should be timestamped to prevent data duplication or manipulation. 

 

f) Data retention requirements: 

 

User profiles and associated data should be retained indefinitely unless requested otherwise by the user. 

Exercise routines and nutritional data may be stored for a predetermined period or until modified or deleted by the user. 

Physical therapy exercises and progress tracking records should be retained for reference during ongoing rehabilitation and progress monitoring. 

4. Regular backups should be performed to prevent data loss and ensure continuity of service.  

## **4.0 Video**
- **LINK:** https://youtu.be/dwqVAk32trg

## **5.0 Project management: **
- **LINK:** https://github.com/MartinBetancur/PocketGymbro-Project/wiki/Weeklys