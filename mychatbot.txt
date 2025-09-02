import random
import time

# Simple dictionary (expandable)
dictionary = {
    "python": "A popular programming language known for its simplicity.",
    "ai": "Artificial Intelligence - making machines smart.",
    "cloud": "Using remote servers on the internet to store and manage data."
}

reminders = []

user_memory = {"name": None, "color": None}

def chatbot():
    print("🤖 Hello! I'm your chatbot. Type 'quit' to exit.")
    while True:
        user = input("You: ").lower()

        if user == "quit":
            print("🤖 Goodbye, have a nice day!")
            break

        # Greeting
        elif "hello" in user or "hi" in user:
            print("🤖 Hi there! What's up?")

        # Calculator
        elif user.startswith("calc "):
            try:
                expression = user.replace("calc ", "")
                result = eval(expression)
                print(f"🤖 Answer: {result}")
            except:
                print("🤖 Oops! That’s not a valid math expression.")

        # Dictionary
        elif user.startswith("define "):
            word = user.replace("define ", "").strip()
            meaning = dictionary.get(word, "Sorry, I don't know that word yet.")
            print(f"🤖 {meaning}")

        # Reminder
        elif user.startswith("remind me "):
            task = user.replace("remind me ", "").strip()
            reminders.append(task)
            print(f"🤖 Reminder added: '{task}'")

        elif user == "show reminders":
            if reminders:
                print("🤖 Your reminders:")
                for r in reminders:
                    print(f" - {r}")
            else:
                print("🤖 No reminders yet.")

        # Rock Paper Scissors
        elif "rock" in user or "paper" in user or "scissors" in user:
            options = ["rock", "paper", "scissors"]
            bot_choice = random.choice(options)
            print(f"🤖 I choose {bot_choice}!")
            if user == bot_choice:
                print("🤖 It's a tie!")
            elif (user == "rock" and bot_choice == "scissors") or \
                 (user == "paper" and bot_choice == "rock") or \
                 (user == "scissors" and bot_choice == "paper"):
                print("🤖 You win! 🎉")
            else:
                print("🤖 I win! 😎")

        # Memory (Name & Favorite Color)
        elif user.startswith("my name is "):
            user_memory["name"] = user.replace("my name is ", "").title()
            print(f"🤖 Nice to meet you, {user_memory['name']}!")

        elif user.startswith("my favorite color is "):
            user_memory["color"] = user.replace("my favorite color is ", "")
            print(f"🤖 Got it! I’ll remember that your favorite color is {user_memory['color']}.")

        elif "who am i" in user:
            if user_memory["name"]:
                print(f"🤖 You are {user_memory['name']}.")
            else:
                print("🤖 I don’t know your name yet.")

        elif "my color" in user:
            if user_memory["color"]:
                print(f"🤖 Your favorite color is {user_memory['color']}.")
            else:
                print("🤖 You haven’t told me your favorite color.")

        else:
            print("🤖 I'm still learning! Try asking me something else.")

# Run chatbot
chatbot()
