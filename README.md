# number-guessing-game
A simple command-line game built with Python where the computer generates a random number and the player tries to guess it with hints like "too high" or "too low".


    import random

    print("🎮 Welcome to the Number Guessing Game!")
    print("I am thinking of a number between 1 and 100.")

    number = random.randint(1, 100)
    attempts = 0

    while True:
    guess = int(input("Enter your guess: "))
    attempts += 1

    if guess < number:
        print("Too low! Try again.")
    elif guess > number:
        print("Too high! Try again.")
    else:
        print("🎉 Congratulations! You guessed the number.")
        print("Total attempts:", attempts)
        break
