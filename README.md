letter_counting_ai/
│
├── reasoning_engine.py
├── chain_of_thought.py
├── llm_prompt.py
├── demo.py
└── README.md

reasoning_engine.py
class LetterCountingAI:
    def __init__(self, text: str, target: str):
        self.text = text
        self.target = target.lower()

    def reason(self):
        count = 0
        steps = []

        for index, char in enumerate(self.text):
            char_lower = char.lower()

            if char_lower == self.target:
                count += 1
                steps.append(
                    f"Step {index + 1}: '{char}' == '{self.target}' → count = {count}"
                )
            else:
                steps.append(
                    f"Step {index + 1}: '{char}' ≠ '{self.target}' → count = {count}"
                )

        return count, steps


chain_of_thought.py
def generate_chain_of_thought(text, letter):
    explanation = []
    count = 0

    explanation.append(f"Target letter: '{letter}'")
    explanation.append(f"Input text: '{text}'\n")

    for i, char in enumerate(text):
        if char.lower() == letter.lower():
            count += 1
            explanation.append(
                f"Character {i + 1} ('{char}') matches → increment count to {count}"
            )
        else:
            explanation.append(
                f"Character {i + 1} ('{char}') does not match → count remains {count}"
            )

    explanation.append(f"\nFinal Answer: {count}")
    return "\n".join(explanation)


llm_prompt.py
    LETTER_COUNTING_PROMPT = """
You are a reasoning assistant.

Task:
Count how many times the letter '{letter}' appears in the word '{word}'.

Rules:
- Examine each character one by one.
- Maintain a running total.
- Show your reasoning before giving the final answer.

Example:
Word: "apple"
Letter: "p"
Reasoning:
a → 0
p → 1
p → 2
l → 2
e → 2
Final Answer: 2

Now solve:
Word: "{word}"
Letter: "{letter}"
"""



demo.py
from reasoning_engine import LetterCountingAI
from chain_of_thought import generate_chain_of_thought

def main():
    text = "Mississippi"
    letter = "s"

    ai = LetterCountingAI(text, letter)
    count, steps = ai.reason()

    print("\n🧠 LETTER COUNTING AI (Symbolic Reasoning)\n")
    for step in steps:
        print(step)

    print(f"\n✅ Final Count: {count}")

    print("\n" + "=" * 60)

    print("\n🧩 CHAIN-OF-THOUGHT OUTPUT\n")
    explanation = generate_chain_of_thought(text, letter)
    print(explanation)

if __name__ == "__main__":
    main()

README.md
# Teaching an LLM to Reason: Letter Counting AI

This project demonstrates how explicit reasoning (Chain-of-Thought)
can be taught using a simple but powerful task: counting letters.

## Why Letter Counting?
- Forces step-by-step reasoning
- Easy to verify correctness
- Used in LLM research and alignment studies

## Run:
python demo.py
