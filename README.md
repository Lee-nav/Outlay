OUTLAY: TEAM README
Expense tracker with CRUD. Stack: HTML, CSS, JavaScript, localStorage. No backend.

Members: Andrew, Dyniel, Jeremy, Lee

STATUS

Done:
- index.html (skeleton) by Person 1 (Lee)

Left:
- style.css (Person 2)
- script.js core (Person 3)
- actions.js (Person 4)
- Merge, testing, and demo (everyone)

SHARED ELEMENT IDS
Do not rename these. All files depend on them.

form, id, description, amount, date, category, error, submit, cancel, filter, list, total

DATA MODEL
Each expense is an object:
- id: string, made with Date.now().toString()
- description: text
- amount: number greater than zero
- date: string in YYYY-MM-DD format
- category: Food, Transport, Shopping, Bills, or Other

Array name: expenses
localStorage key: "expenses"

FILE LINKS IN index.html
Link the files in this order at the bottom of the body:
1. script.js
2. actions.js

------------------------------------------------------------
PERSON 2: CSS (style.css)
------------------------------------------------------------
Follow these design rules:
- Font: -apple-system, BlinkMacSystemFont, "SF Pro Text", "Helvetica Neue", Arial, sans-serif
- Background: #f5f5f7
- Cards: white, 18px radius, very light shadow
- Text: #1d1d1f
- Muted text: #86868b
- Accent: #0071e3 for the main button
- Delete color: #ff3b30
- Inputs: 12px radius, gray fill, blue border on focus
- Layout: one centered column, 560px max width
- Spacing: 16px between cards, 20px inside cards
- No icons, gradients, or heavy shadows

Tasks:
1. Style the page, heading, and total card.
2. Style the form, inputs, select, and buttons.
3. Style the list rows, the Edit and Delete links, and the empty state.
4. Style the error text in red.
5. Add a hidden class that sets display to none.
6. Check the layout on a phone-width screen.

Classes you must support (used by the JS):
card, total-card, label, total, row, primary, secondary, hidden, error, filter, list, info, name, meta, amount, actions, link, delete, empty

------------------------------------------------------------
PERSON 3: JS CORE (script.js)
------------------------------------------------------------
Tasks:
1. Load the array: let expenses = JSON.parse(localStorage.getItem("expenses")) || [];
2. Write save() to store the array in localStorage.
3. Write money(n) to format numbers as currency.
4. Write escapeHtml(text) to block unsafe HTML in descriptions.
5. Write render() to:
   - read the filter value
   - filter and sort the expenses, newest first
   - update the total with reduce
   - print each row into the list
   - show "No expenses yet." when the list is empty
   Each row needs an Edit button and a Delete button with data-action and data-id attributes.
6. Write the form submit handler for create:
   - read the form values
   - push a new object into expenses
   - call save(), resetForm(), and render()
7. Call render() when the page loads.

Share these function names with Person 4: save, render, resetForm

------------------------------------------------------------
PERSON 4: JS ACTIONS (actions.js)
------------------------------------------------------------
Tasks:
1. Validation, called before create and update:
   - block empty fields
   - block amounts of zero or less
   - show the message in the element with id "error"
2. Edit:
   - one click listener on the list
   - on Edit, find the expense by id
   - fill the form fields
   - set the hidden id field
   - change the submit button text to "Save changes"
   - show the Cancel button
3. Update:
   - if the hidden id field has a value, update the existing object instead of creating a new one
4. Delete:
   - on Delete, ask with confirm()
   - remove the expense by id
   - call save() and render()
5. Cancel button: call resetForm().
6. Filter: call render() when the filter dropdown changes.

Person 4 also owns testing and the demo script.

------------------------------------------------------------
PERSON 1: REMAINING TASKS
------------------------------------------------------------
1. Set up the shared repo or folder and share the link.
2. Confirm the IDs in index.html match the list above.
3. Merge the files at the end.
4. Write the report intro and the setup section.

------------------------------------------------------------
TEST CHECKLIST
------------------------------------------------------------
[ ] Add an expense and see it in the list.
[ ] The total matches your math.
[ ] Submit an empty form and see an error.
[ ] Enter an amount of 0 and see an error.
[ ] Edit an expense and save the change.
[ ] Click Cancel while editing and see the form reset.
[ ] Delete an expense and confirm the list updates.
[ ] Filter by category and see the total change.
[ ] Refresh the page and see your data.

------------------------------------------------------------
DEMO STEPS
------------------------------------------------------------
1. Add three expenses in different categories.
2. Show the total.
3. Filter by one category.
4. Edit an amount.
5. Delete an entry.
6. Refresh the page.

------------------------------------------------------------
GIT RULES (if you use GitHub)
------------------------------------------------------------
- Each person works only in their own file.
- Pull before you push.
- Write short commit messages, for example: "Add delete handler".
