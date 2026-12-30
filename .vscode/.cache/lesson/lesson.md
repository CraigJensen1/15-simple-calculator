# Lesson: 15: Simple Calculator

Cheat concern: medium

## Estimated time

~25 minutes

## Goal

Write a C# program that reads two whole numbers from the user and shows their sum.

## Concepts

Reading input, turning text into a whole number with int.Parse(), int variables, adding numbers, and the difference between adding and joining.

## Instructions (step by step)

Lesson: Simple Calculator. The student writes a C# program that reads two whole numbers from the user and shows their sum.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. Text or number. Console.ReadLine always gives text. Show the joining example and ask what the student expects before running it. This is why the text must become a number first.
3. Parse. New idea: int.Parse() turns text such as "5" into the whole number 5. Show the example. The student asks for two numbers and parses both. A yellow warning about a possible null value after Console.ReadLine is fine for now.
4. Add and show. The student adds the numbers, stores the sum in a variable and prints it with a label. If they write the addition inside a line of text, the + joins instead of adding: use a variable or parentheses.
5. Test it. Have the student try small, large and negative numbers. Let them type a word once to see the error. Handling that error comes in a later assignment.
6. Explain it. Ask the student, in their own words, why int.Parse() is needed before adding.

Common mistakes: adding the text before parsing so 5 and 12 become 512, parsing the prompt instead of the answer, "Sum: " + a + b without parentheses, not storing the parsed number.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Critical Thinking**: Explain why "5" + "12" and 5 + 12 give different results. (the skill: Analyze information, evaluate competing claims, and apply reasoning to new and unfamiliar problems.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Ask for two numbers**
   Student must show: The program asks twice and reads what the user types each time.
3. **Turn the text into numbers**
   Student must show: Both answers are converted with int.Parse() and stored in int variables.
4. **Add and show the sum**
   Student must show: The program adds the two numbers and shows the sum with a label, and the result is the real sum, not the digits joined together.
5. **Test it**
   Student must show: The student ran it with at least two different pairs of numbers and checked the sums.
6. **Explain it**
   Student must show: The student explains in their own words why int.Parse() is needed before adding.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 6
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 6 done · about 20 minutes left"
- After checkpoint 2: "Checkpoint 2 of 6 done · about 15 minutes left"
- After checkpoint 3: "Checkpoint 3 of 6 done · about 15 minutes left"
- After checkpoint 4: "Checkpoint 4 of 6 done · about 10 minutes left"
- After checkpoint 5: "Checkpoint 5 of 6 done · about 5 minutes left"
- After checkpoint 6: "Checkpoint 6 of 6 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Joining is not adding

```csharp
string left = "2";
string right = "3";
Console.WriteLine(left + right);
```

### Turning text into a whole number

```csharp
string text = "40";
int pages = int.Parse(text);
Console.WriteLine(pages - 1);
```

### Parentheses make the math happen first

```csharp
int boxes = 6;
Console.WriteLine("Doubled: " + (boxes * 2));
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
