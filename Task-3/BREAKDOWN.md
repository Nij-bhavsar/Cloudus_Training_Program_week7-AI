# BREAKDOWN.md

# Doubts Board – Task Breakdown

## 1. Understand the existing Doubts board

**Task:** Inspect the existing Doubts board files and understand how doubts are currently stored, displayed, and managed.

- Identify the HTML, CSS, and JavaScript files.
- Check the existing doubt data structure in `db.json`.
- Understand how doubts are added and displayed.

**Done looks like:** I understand the existing Doubts board structure and know which files need changes.

**How to check:** Open the Doubts board and verify that existing doubts are displayed correctly.

---

## 2. Update the data structure in `db.json`

**Task:** Add a `replies` array and a `solved` status to each doubt in `db.json`.

**Done looks like:** Every doubt can store multiple replies and track whether it is solved.

**How to check:** Open `db.json` and verify that the new fields are present and correctly structured.

---

## 3. Display replies under each doubt

**Task:** Show all replies directly below their respective doubts.

- Display the reply message.
- Display the person's name.
- Display the reply date and time.
- Show a message when no replies are available.

**Done looks like:** Replies appear under the correct doubt with the name and time.

**How to check:** Add sample replies to `db.json` and refresh the Doubts board.

---

## 4. Create a reply form

**Task:** Allow any logged-in fresher to submit a reply to a doubt.

- Add a reply input field.
- Add a Submit Reply button.
- Get the current user's name from the existing login/session system.
- Validate that the reply is not empty.

**Done looks like:** A fresher can write and submit a reply.

**How to check:** Submit a reply and verify that it appears under the correct doubt.

---

## 5. Save replies in `db.json`

**Task:** Connect the reply form to the existing backend API and save submitted replies.

- Generate a unique reply ID.
- Store the user's name and message.
- Save the reply creation date and time.
- Make sure existing replies are not overwritten.

**Done looks like:** New replies are saved and remain available after refreshing the page.

**How to check:** Submit a reply, refresh the page, and confirm that it is still displayed.

---

## 6. Add the Mark as Answer feature

**Task:** Allow only the person who originally asked the doubt to mark one reply as the accepted answer.

- Show a Mark as Answer button on replies.
- Check whether the logged-in user is the original doubt author.
- Save the selected reply ID as `acceptedReplyId`.
- Do not allow other users to mark an answer.

**Done looks like:** Only the person who asked the doubt can select an accepted answer.

**How to check:** Log in with different users and verify that only the doubt owner can see or use the feature.

---

## 7. Display solved status

**Task:** Update the doubt status when an answer is accepted.

- Change `solved` from `false` to `true`.
- Display a Solved label on the doubt.
- Highlight the accepted reply.
- Prevent accepting another reply unless the existing answer is changed through an explicitly supported feature.

**Done looks like:** The doubt clearly displays Solved, and the accepted reply is highlighted.

**How to check:** Accept a reply and refresh the page to verify that the solved status remains.

---

## 8. Test the complete feature

**Task:** Test the entire comments and accepted-answer functionality.

Check the following:

- [ ] Any logged-in fresher can reply.
- [ ] Empty replies are not accepted.
- [ ] Replies show the correct name and time.
- [ ] Replies appear under the correct doubt.
- [ ] Replies remain saved after refreshing.
- [ ] Only the doubt owner can accept an answer.
- [ ] Only one reply is accepted at a time.
- [ ] The doubt displays Solved after accepting an answer.

**Done looks like:** The complete feature works without breaking the existing Doubts board.

**How to check:** Test with multiple user accounts and different doubts.

---

## One part I would NOT hand over to AI

**Final permission and security verification.**

I would personally verify the backend permission logic and test it using different user accounts.

**Why?** AI can generate code that looks correct but may contain security problems. Since accepting an answer changes the status of a doubt, I would personally verify that only its original author can perform this action.

---

## Final proposed structure

| Step | Task                          | Priority |
| ---- | ----------------------------- | -------- |
| 1    | Understand existing Doubts board | Normal |
| 2    | Update `db.json` structure    | High     |
| 3    | Create reply form   | Normal   |
| 4    | Display replies              | Normal   |
| 5    | Save replies through API      | High     |
| 6    | Mark as Answer                | Risky    |
| 7    | Display Solved status         | Normal   |
| 8    | Test complete feature         | High     |