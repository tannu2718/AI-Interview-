import random

questions = [
    "Tell me about yourself.",
    "What are your strengths?",
    "What are your weaknesses?",
    "Why should we hire you?",
    "Where do you see yourself in 5 years?",
    "Why do you want this job?",
    "Tell me about a project you have worked on.",
    "What are your career goals?"
]

print("=" * 50)
print("        AI INTERVIEW AGENT")
print("=" * 50)

name = input("Enter your name: ")
role = input("Enter the job role you are applying for: ")

print(f"\nHello {name}! Welcome to your {role} interview.")
print("Answer each question honestly and clearly.\n")

score = 0

selected_questions = random.sample(questions, 5)

for i, question in enumerate(selected_questions, 1):
    print(f"Question {i}: {question}")
    answer = input("Your answer: ")

    # Simple answer evaluation
    if len(answer.strip()) >= 30:
        score += 2
        print("Feedback: Good! Your answer has enough detail.\n")
    elif len(answer.strip()) >= 10:
        score += 1
        print("Feedback: Try to give a more detailed answer.\n")
    else:
        print("Feedback: Your answer is too short. Explain your point clearly.\n")

print("=" * 50)
print("           INTERVIEW RESULT")
print("=" * 50)

print(f"Candidate: {name}")
print(f"Role: {role}")
print(f"Score: {score}/10")

if score >= 8:
    print("Excellent performance! 🌟")
elif score >= 5:
    print("Good performance. Keep practicing! 👍")
else:
    print("Needs improvement. Practice answering interview questions. 💪")

print("\nThank you for attending the interview!")
