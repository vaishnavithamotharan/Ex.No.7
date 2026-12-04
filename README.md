# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date: 04/11/2026
# Register no. 212225040479
# Aim:
To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# Explanation: 
Prompt:
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."
Procedure:
1. Define the core requirements of a personal productivity assistant.
2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).
3. Simulate natural user interaction through a simple interface or command-line system.
4. Collect feedback or inputs from users and adapt responses accordingly.
5. (Optional) Integrate basic memory to simulate preference adaptation.
EXPECTED OUTPUT: - (attached the drive link)
Output (Example Response by LLM):
Personal Productivity Assistant Features:
1. Daily Task Manager:
o Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
o Organize tasks by priority and deadline.
o Provide daily summaries and pending items.
2. Smart Scheduler:
o Schedule events and set reminders using contextual understanding.
o Notify user of overlapping appointments or free time slots.
3. Wellness Tips Generator:
o Suggest daily wellness advice (hydration, exercise, screen-time breaks).
o Adapt suggestions based on past user preferences and responses.

# AI TOOLS REQUIRED:
1. ChatGPT
2. Python
3. Google Colab / Jupyter Notebook

# EXPERIMENT OVERVIEW:
In this experiment, a personal productivity assistant is developed using prompt engineering techniques. The application helps users manage daily tasks, prepare schedules, receive reminders, get wellness suggestions, and answer general queries. Different prompting techniques are used to improve the accuracy and relevance of AI-generated responses.

# PROBLEM IDENTIFICATION:
Managing daily activities, remembering important tasks, maintaining schedules, and balancing personal and academic responsibilities can be difficult. A prompt-based personal assistant can simplify these activities by providing organized suggestions and useful recommendations.

## PROMPT DESIGN:

# 1. SIMPLE PROMPT:
Prompt:
Act as a personal assistant. Suggest five useful ways to manage daily activities and improve productivity.

# Expected Output:
1. Prepare a daily task list.
2. Set priorities for important tasks.
3. Follow a proper schedule.
4. Take regular breaks.
5. Review completed tasks.

# 2. INTERMEDIATE PROMPT:
Prompt:
Act as a personal productivity assistant. Create a daily schedule for a student who needs to attend college, complete assignments, study for examinations, and spend time relaxing. Present the schedule in a table format.

# Expected Output:

6:00 AM – Wake up and get ready

8:00 AM – Attend college

4:00 PM – Return home and take rest

5:00 PM – Complete assignments

6:00 PM – Study for examinations

7:30 PM – Personal activities

8:30 PM – Dinner

9:00 PM – Revise important topics

10:00 PM – Sleep

# 3. ADVANCED PROMPT:
Prompt:
Act as an intelligent personal productivity assistant. Help users manage their daily activities by providing the following features:

1. Task Management – Organize daily tasks according to priority.
2. Schedule Planning – Generate daily and weekly schedules.
3. Reminder Suggestions – Identify important deadlines and upcoming activities.
4. Wellness Tips – Provide general suggestions for maintaining a healthy routine.
5. General Queries – Answer user questions clearly.
6. Personalized Recommendations – Modify suggestions according to user preferences.

Provide simple, structured, and practical responses.

# Expected Output:
The assistant organizes tasks, prepares schedules, suggests reminders, provides wellness tips, and generates personalized recommendations based on user requirements.

# PYTHON PROGRAM:
```

def personal_assistant():
    print("===== PERSONAL PRODUCTIVITY ASSISTANT =====")
    print("1. Task Management")
    print("2. Schedule Planning")
    print("3. Reminder Suggestions")
    print("4. Wellness Tips")
    print("5. General Productivity Tips")

    choice = input("Enter your choice: ")

    if choice == "1":
        print("\nTASK MANAGEMENT")
        print("1. Complete important tasks first")
        print("2. Prepare a daily task list")
        print("3. Track pending activities")

    elif choice == "2":
        print("\nDAILY SCHEDULE")
        print("6:00 AM - Wake up")
        print("8:00 AM - College / Work")
        print("4:00 PM - Rest")
        print("5:00 PM - Complete tasks")
        print("7:00 PM - Personal activities")
        print("9:00 PM - Review daily progress")

    elif choice == "3":
        print("\nREMINDER SUGGESTIONS")
        print("1. Set assignment reminders")
        print("2. Remember important meetings")
        print("3. Check upcoming deadlines")

    elif choice == "4":
        print("\nWELLNESS TIPS")
        print("1. Drink sufficient water")
        print("2. Maintain proper sleep")
        print("3. Take regular breaks")
        print("4. Exercise regularly")

    elif choice == "5":
        print("\nPRODUCTIVITY TIPS")
        print("1. Avoid distractions")
        print("2. Set achievable goals")
        print("3. Follow a timetable")
        print("4. Review completed tasks")

    else:
        print("Invalid choice")
```


# SAMPLE OUTPUT:

===== PERSONAL PRODUCTIVITY ASSISTANT =====
1. Task Management
2. Schedule Planning
3. Reminder Suggestions
4. Wellness Tips
5. General Productivity Tips

# Enter your choice: 1

TASK MANAGEMENT
1. Complete important tasks first
2. Prepare a daily task list
3. Track pending activities

# COMPARISON OF PROMPTING TECHNIQUES:

1. Simple Prompting:
Provides basic instructions and generates general suggestions.

2. Intermediate Prompting:
Provides additional context and generates more relevant and organized responses.

3. Advanced Prompting:
Uses multiple instructions and generates detailed responses based on different user requirements.

# OBSERVATION:
1. Simple prompting generates basic productivity suggestions.
2. Intermediate prompting generates organized daily schedules.
3. Advanced prompting provides multiple features and personalized recommendations.

# ADVANTAGES:
1. Helps manage daily activities.
2. Improves time management.
3. Reduces the chances of forgetting important tasks.
4. Provides useful wellness suggestions.
5. Improves personal productivity.
6. Supports personalized recommendations.

# APPLICATIONS:
1. Personal task management.
2. Student study planning.
3. Office schedule management.
4. Daily reminder systems.
5. Personal wellness assistance.

# FUTURE ENHANCEMENTS:
1. Integrate ChatGPT API for real-time responses.
2. Add voice-based interaction.
3. Include automatic reminder notifications.
4. Store user preferences using a database.
5. Develop a mobile application.


# Result: 
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
 Understand how to tailor LLM prompts to real-life applications.
 Foster creativity by designing features suited to their personal or academic lives.
 Learn prompt engineering techniques for optimal interaction with AI tools.
 Experience the versatility and utility of generative AI in solving everyday problems.
