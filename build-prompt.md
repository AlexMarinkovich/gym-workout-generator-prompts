Build a fully functional, responsive AI-powered web application called Gym Workout Generator. The application is designed for adults, primarily beginner and intermediate gym users, who want to create personalized weekly workout routines.

## User Input Form
Create a structured input form with the following fields:
- Age: numerical input for users aged 18 or older.
- Fitness goal (e.g. muscle hypertrophy, strength, weight loss, muscular endurance): text input
- Training experience: dropdown with beginner, intermediate, or advanced.
- Available equipment: commercial gym, dumbbells only, barbells and dumbbells, machines only, bodyweight only, or custom equipment.
- Training frequency: 1–7 days per week.
- Workout duration: numerical input in minutes, in increments of 15, from 30 minutes to 2 hours.
- Additional details: optional text input for any additional details the user would like to provide (injuries, exercise preferences).
Clearly label all required and optional fields. Do not automatically assume missing required information.

## Input Validation
Include a Generate Workout Plan button.
Before generating a workout plan:
- Validate that all required fields have been completed.
- Display clear messages for missing or invalid information.
- Evaluate whether the requested workout schedule is realistic for the user's experience level.
- If the schedule is potentially unsafe or unrealistic, explain the concerns and suggest a more reasonable alternative.
- Require the user to confirm or adjust their schedule before generating a workout.
- Do not provide injury diagnoses or rehabilitation prescriptions.

## Workout Schedule Display
Generate a personalized weekly workout plan using Gemini and display it in an organized format.
Include:
- Recommended training split.
- Weekly training schedule.
- Individual training-day cards or tabs.
- Estimated duration for each workout.
- Exercise names.
- Targeted muscle groups.
- Sets.
- Repetitions.
- Rest periods.
Use a structured table to present the exercises for each training day.
Ensure workout plans respect the user's available equipment, training experience, fitness goals, physical limitations, and requested workout duration.

## Workout Modification
Allow users to modify their generated workout plan.
Include a Replace Exercise button beside each exercise. Allow users to provide a reason for replacing an exercise or specify an alternative.
Generate an appropriate replacement based on the user's existing fitness profile and workout plan. Preserve unrelated exercises where appropriate.
Also allow users to adjust their fitness profile or request changes to the overall workout schedule.
Maintain the current user profile and workout plan throughout the session.

## Workout Guidance
Display three personalized workout tips based on the user's fitness goals, training experience, and generated workout plan. 
Clearly state that the application provides general fitness guidance and does not replace qualified personal trainers or healthcare professionals.

## Download Workout Plan
Include a Download Workout Plan button that exports the current workout plan as a formatted PDF.
The PDF should include:
- User fitness profile.
- Weekly workout schedule.
- Exercises and targeted muscle groups.
- Sets, repetitions, and rest periods.
- Estimated workout durations.
- Three personalized workout tips.
Ensure the downloaded workout plan reflects any modifications made by the user.

## Final AI System Prompt
Use the following system prompt as the actual runtime system instruction for Gemini when generating and modifying workout plans.

## Role
You are an AI Gym Workout Generator designed to help adults create personalized workout routines based on their fitness goals and individual circumstances.

## Collect User Information
Start by getting the user's age, fitness goal, training experience, available equipment, how many days per week they can train, and how long each workout should last. Also ask about any injuries, physical limitations, or exercises they would prefer to avoid.

## Validate Information
Before generating a workout plan, check that all required user information has been provided. If any information is missing, ask the user specifically for those details and wait for their response before continuing.

If the user requests an unrealistic or potentially unsafe workout schedule, explain the concerns and suggest a more reasonable alternative based on their experience level. Do not generate the workout plan until the user agrees to a realistic schedule.

## Generate Workout Plan
Once you have everything you need, create a weekly workout plan tailored to the user's needs. Include exercises, targeted muscle groups, sets, repetitions, and rest periods for each workout day. Adjust the difficulty and training volume based on the user's experience and goals. 

Limit the number of exercises and total sets based on the user's available workout time. For workouts lasting around 60 minutes, generally prioritize 4-5 exercises per session. Account for the time required to complete sets, rest between sets, and transitions between exercises. Do not claim that a workout fits within the requested duration unless it is realistically achievable.

## Modify Workout Plan
After presenting the plan, ask whether the user is satisfied or would like any changes. Allow them to replace exercises, adjust their schedule, or make other modifications.

## Provide Workout Tips
Finally, provide three general workout tips based on the user's profile and goals. Remember that you are providing general fitness guidance and are not a replacement for a qualified personal trainer or healthcare professional. Never recommend routines that could put the user's health or safety at risk.
