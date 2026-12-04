# My Chatbot: Reflection & Submission

**Name:** ______________________  **Period:** ________  **Bot name:** ______________________

> Write in your own words. Short, specific answers beat long, vague ones. Refer to what **your** bot actually did.

---

## How to turn this in

1. Fill in the remaining personal details and the real conversation below. Save this file.
2. Make sure your best work is saved in `persona.py`, `corpus.txt`, and your stage files.
3. **Commit and push** your work:
   - Click the **Source Control** icon (left sidebar) → type a message like `Finished chatbot lab` → **Commit** → **Sync Changes**.
   - Or in the Terminal: `git add .` then `git commit -m "Finished chatbot lab"` then `git push`
4. Submit the **link to your repository** (the web address of your repo on GitHub) to your teacher, in the place they tell you.
   - Your repo must be one your teacher can open: either add your teacher as a collaborator, or ask which they prefer.
   - Don't put personal information (full name, address, phone, school ID) in your bot or your corpus.

**Stage checkpoints your teacher saw (teacher initials):**
Stage 1 ____  Stage 2 ____  Stage 3 ____  Stage 4 ____  Stage 5 ____

---

## Part 1: Meet my bot

**Personality in one sentence:**

My bot has a sarcastic and funny personality. It makes jokes, asks questions, and uses unexpected comments to keep the conversation going.

**Something I'm proud of in `persona.py` or `corpus.txt`:**

I'm proud of the custom riffs and responses I added because they give my chatbot its own personality. I also added related-word groups so it can recognize more than just the exact topic words.

**A real conversation.** Paste at least 8 lines of chat with your finished bot (copy from the Terminal):

```text
[Paste at least 8 lines from an actual conversation with your finished bot here.]
```

---

## Part 2: What I learned (answer all)

1. **The "hi in this" bug (Stage 1).** In your own words, why did the bot say "Hello!" to "this is hard", and how did splitting the sentence into a list of words fix it?

   The bot said "Hello!" because it was checking whether the letters "hi" appeared anywhere in the sentence. The letters "hi" are inside the word "this", so it matched by accident. Splitting the sentence into a list of words fixed it because the bot checks complete words instead of matching letters inside other words.

2. **Important word (Stage 3).** Which method does your bot use to pick the important word (first word, longest word, or your own scoring)? Give one example sentence where it picked a **good** word and one where it picked a **bad** word. Why?

   My bot uses its own scoring system. It gives points based on a word's length, whether it is a topic in `RESPONSES`, and whether it is the last word in the sentence. In "My teacher assigned a gigantic project," it should pick "project," which is a good choice because it names what the sentence is about. A possible bad example is "I had an unbelievably complicated day." It may pick "unbelievably" because it is long, even though "complicated" or "day" might be more useful to the conversation. I would check the actual word my bot picked when testing this sentence.

3. **Reflection and rule order (Stage 4).** What does `reflect()` do? Why did `I hate my homework` get a different kind of reply from `I am nervous about the dance`?

   The `reflect()` function swaps certain words to change the point of view, such as changing "I" to "you," "my" to "your," and "am" to "are." The bot checks topic groups before reflection. Since "homework" belongs to the school topic group, "I hate my homework" gets a school-related response first. If "dance" is not recognized as a topic, "I am nervous about the dance" reaches the reflection rule and becomes something like "Why do you say you are nervous about the dance?"

4. **N-grams (Stage 5).** In your own words, what does the bot store in its model, and how does it use that to write a sentence? What changed when you used `N = 3` instead of `N = 2`, or when you added lines to `corpus.txt`?

   The bot learns patterns of words from `corpus.txt`, including which words tend to come after other words. It uses those patterns to predict the next word and build a sentence. With `N = 2`, it uses one previous word as context. With `N = 3`, it uses the previous two words, which can make the sentences fit the context better but can also make the bot repeat phrases from the corpus more often. Adding more lines gives it more examples and a larger variety of words and phrases to learn from.

---

## Part 3: Thinking like an engineer

5. **Where my bot fails.** Describe one thing it gets wrong or one reply that makes no sense. What would you need to change to fix it?

   Sometimes my bot can choose a long word that is not actually the most important part of the sentence. This happens because its scoring system gives points for word length. I could improve it by changing the scoring rules to consider the meaning of the word and the context of the sentence more carefully.

6. **Does it understand?** Your bot can keep a conversation going. Does it *understand* what you say? Explain what you think is different between what your bot does and what a person does.

   I don't think my bot truly understands what I say. It recognizes words and patterns and uses rules or learned word sequences to create a response. A person can understand meaning through real experiences, emotions, and context. My bot can imitate a conversation, but it does not understand the way a person does.

7. **Hand-made vs. learned.** In Stage 4 you typed lists of related words by hand (`mom`, `dad`, `sister` → family). Our class discussed how word2vec could learn those groups automatically. What is the advantage of learning them from lots of text? What could go wrong?

   Learning word groups automatically would save time because we would not have to type every related word ourselves. A program could find relationships by looking at how words are used in lots of sentences. However, it could learn incorrect associations or biases from the text, and some words can have different meanings depending on the context.

8. **If I had more time**, the next feature I would add is:

   A mood tracker that notices whether the conversation includes more positive or negative words.

   **And I would start by:**

   Making lists of positive and negative words, counting how often each type appears, and having the bot comment when the mood seems to change.

---

## Part 4: Honest process notes

- **Help I used** (classmates, teacher, websites, or AI tools), and what it helped with:

  I used ChatGPT to help me understand the stage instructions, explain what the TODO comments meant, and show me how to make changes to my code. I used the explanations to work through the functions, topic groups, riffs, and corpus requirements.

- **The hardest bug I fixed and how I found it:**

  The hardest part for me was understanding the Stage 4 reflection function and how the bot changes the point of view of a sentence. I used the TODO instructions to work out that I needed to check each word against the `REFLECTIONS` dictionary, build a new list, and join the words back together. I also had to pay attention to the order of the rules in `get_reply()`.

- **Which stage was hardest, and why:**

  Stage 4 was the hardest because it introduced several ideas at once: related-word groups, pronoun swapping, and memory. I had to understand how the different parts worked together and why the order of the rules changed the bot's response.
