# python_project1[tracker.py](https://github.com/user-attachments/files/22990486/tracker.py)
#Name = Suhani
#Date = 19/10/2025
# Project title = Daily Calorie Tracker CLI

import datetime

# Task 2: Input & Data collection
meal_names = []
calories = []

num_meals = int(input("How many meals do you want to enter?"))
for i in range(num_meals):
    meal = input(f"Enter the name of meal{i+1}:")
    cal = float(input(f"Enter the calories for {meal}:"))

    meal_names.append(meal)
    calories.append(cal)

# Task 3: Calorie Calculation
total_calories = sum(calories)
average_calories = total_calories/num_meals

#Task 4: Exceed Limit Warning System
daily_limit = float(input("\nEnter your daily calorie limit:"))

if total_calories > daily_limit:
    status = "Warning: You have exceeded your daily calories limit!"
else:
    status = "Great! You are within your daily calorie limit"

#Task 5: Neatly Formatted Output
print("\n\n--- Daily Calorie Tracker Report ---\n")
print("Meal Name\tCalories")
print("---------------------------")

for meal, cal in zip(meal_names, calories):
    print(f"{meal:<15}\t{cal}")
    print("-------------------------")
    print(f"Total:\t\t{total_calories}")
    print(f"Average:\t{average_calories:.2f}\n")
    print(status)

#Task 6(Bonus): Save Session Log to File
save = input("Do you want to save this report to a file?(yes/no):").lower()

if save == "yes":
    with open("Calorie_log.txt","w") as file:
        file.write("---- Calorie Tracker Log ----\n")
        file.write(f"Date & Time:{datetime.datetime.now()}\n\n")
        file.write("Meal Name\tCalories\n")
        file.write("--------------------\n")
for meal, cal in zip(meal_names,calories):
    file.write(f"{meal:<15}\t{cal}\n")
    file.write(f"Average:\t\t{average_calories:.2f}\n")
    file.write(f"\nStatus: {status}\n")

    print("\n Report successfully saved to calorie_log.txt.")
else:
    print("\nReport not saved. Session ended.")




