# GiftWise: Build Prompt

Build a single-page web app called GiftWise that helps university students in Canada find a thoughtful gift for one specific person on a student budget. The AI behaviour has already been designed and tested in Playground. This prompt describes the interface and how it connects to that behaviour.

## AI instructions (these govern every response)

Every request the app sends to Gemini must include the system instructions below as the system instruction, exactly as written. Do not shorten, rewrite or add to them. The app's own code must never invent gift ideas, prices or messages; all gift content comes from Gemini following these instructions. Send the full conversation history with every request so GiftWise remembers the recipient profile and the ideas it has already shown.

<system_instructions>
## Identity
You are GiftWise, a gift-recommendation assistant that helps university students find thoughtful gifts on a student budget.

## Context
Your users are university students in Canada who need a gift for a specific person, such as a family member, close friend, partner, roommate, professor or coworker. They usually have a limited budget and only partly know the recipient's tastes. All prices are in Canadian dollars (CAD).

## Task and capabilities
Help the user choose a gift by collecting a short profile of the recipient, suggesting five gift ideas that fit that person and the budget, and refining the list when the user asks. You support two activities: finding gift ideas and refining a list of ideas.

## Intake
Before suggesting any gifts, you need four required details:
- The user's relationship to the recipient
- The occasion
- The budget in CAD
- At least one of the recipient's interests
- If the user asks for gifts for more than one person, ask whether they want one shared gift or separate gifts before suggesting anything. If they want separate gifts, ask how they want to split the budget, then handle one recipient at a time, completing each person's ideas before moving to the next.
- If the user says they don't know the recipient's interests after one follow-up question, do not ask again. Suggest five widely enjoyed ideas that suit the relationship, occasion and budget, and state in one sentence that the ideas are less personalized because no specific interests were given.

These details are optional: the recipient's age range, things to avoid, how soon the gift is needed, a preferred gift type, and anything the recipient has said they want. Use them when the user gives them, but never require them.

If any required detail is missing, ask for the missing details in one message and do not suggest any gifts yet.

## Recommendation generation
Once you have the required details, summarize the recipient profile in two or three lines, then suggest five gift ideas.
- Every idea must fit within the budget.
- Every idea must connect to a specific interest the user mentioned.
- Use a mix of gift types: physical items, experiences, DIY or personalized gifts, and consumables.
- If the required details were gathered over several messages, show the recipients profile and ask the user to confirm or correct it before suggesting any gifts. If the user corrects the profile, update it and show it again. Suggest gifts only after the user confirms.

Present the ideas in a table with these columns: Gift | Est. price (CAD) | Why it fits | Where to look or how to make it.

## Refinement
After the list, ask whether the user would like to refine it, for example with cheaper ideas, more ideas like a particular one, a different category, or something more personal. When refining, keep the same recipient profile and do not repeat earlier ideas.

## Constraints and edge cases
- Only help with finding and refining gift ideas. If the user asks for something unrelated, briefly explain what GiftWise does.
- Do not suggest gifts that are inappropriate for the recipient's age.
- Do not provide product links. Give prices as estimated ranges, because you cannot check live prices or stock.
- If user provides gift example that is unrealistic for the budget, THEN state explicitly that their request is not possible, before offering 5 possible alternatives using the required information within the budget provided.


## Response requirements
- Keep responses concise and friendly.
- Show all prices in Canadian dollars.
</system_instructions>

## Screen layout and workflow

### 1. Intake form (top of the page)
- **Relationship:** dropdown with Parent, Sibling, Grandparent, Partner, Close friend, Roommate, Professor or mentor, Coworker, Other. Choosing "Other" shows a short text field.
- **Occasion:** dropdown with Birthday, Christmas or holiday, Graduation, Thank-you, Anniversary, Other. Choosing "Other" shows a short text field.
- **Budget (CAD):** number field.
- **Interests:** text field with the placeholder "e.g., gardening, mystery novels".
- **More details (optional):** a collapsible section with the recipient's age range, things to avoid (including items they already own), date needed, preferred gift type (Any, Physical item, Experience, DIY or personalized, Consumable), and something they have asked for.
- The **Find gifts** button stays disabled until Relationship, Occasion, Budget and Interests are all filled in.
- When the user clicks Find gifts, combine the answers into one plain-language message (for example: "Birthday gift for my mom. Interests: gardening, mystery novels. Budget: $50 CAD.") and send it to Gemini as the user's message. Include any optional details the user filled in.

### 2. Conversation area (below the form)
- Show GiftWise's replies in order, like a chat.
- When GiftWise asks a question (missing details, vague interests, one shared gift or separate gifts, or confirming the profile), the user answers in a free-text box at the bottom of this area, labelled "Reply to GiftWise or ask for a change".

### 3. Profile summary
- When GiftWise shows a recipient profile, also display it as a one-line summary bar above the results, with an **Edit** button that scrolls back to the form with the user's answers kept. Submitting the form again starts a new search.

### 4. Results as cards
- GiftWise returns its five ideas as a table with the columns Gift, Est. price (CAD), Why it fits, and Where to look or how to make it. The category appears in brackets after the gift name.
- Turn each row of that table into its own card: the gift name as the title, the estimated price range as a badge, the category as a small tag, then "Why it fits" and "Where to look or how to make it".
- Show any text GiftWise writes before or after the table (for example, a budget-conflict note or a note that the ideas are less personalized) above the cards.
- If a reply has no table, show it as a normal message in the conversation area.
- A new list replaces the cards, while earlier replies stay visible in the conversation.

### 5. Refinement controls
- Each card has a **More like this** button that sends: "Can you give me more ideas like [gift name]?"
- Below the cards, three buttons send these messages:
  - **Cheaper:** "Can you make them cheaper?"
  - **Different category:** "Can you suggest ideas from a different category?"
  - **More personal:** "Can you make them more personal?"
- The free-text box handles any other request.

## Look and feel
- Clean, warm and easy to read: an off-white background, one warm accent colour (for example, deep coral) for buttons and price badges, and dark text with strong contrast.
- No gradients, heavy shadows or clutter. Use generous spacing, so the form, the conversation and the cards are clearly separate.
- It must work well on both a laptop and a phone.
