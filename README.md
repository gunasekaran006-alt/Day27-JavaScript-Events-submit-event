# Simple Payment Form Validation

A lightweight web application that demonstrates how to handle form submissions using JavaScript. It uses the `submit` event listener to validate user input before processing.

## 🚀 Features
- **Prevent Default Behavior:** Uses `e.preventDefault()` to stop the page from refreshing on submit.
- **Form Validation:** Checks if all fields (Name, Card Number, CVV) are filled.
- **Error Handling:** Displays a dynamic error message if fields are empty.
- **User Feedback:** Shows a success alert upon valid submission.

## 🛠️ Technologies Used
- **HTML5:** Semantic structure for the payment form.
- **JavaScript (ES6+):** Logic for event handling and DOM manipulation.

## 📂 Project Structure
- `index.html` - The main structure of the form.
- `script.js` - Contains the event listener and validation logic.

## 📝 How to Use
1. Clone the repository.
2. Open `index.html` in any browser.
3. Try clicking "Pay" without filling the fields to see the validation error.
4. Fill in the details to see the success message.

## 💡 Concepts Learned
- Accessing DOM elements using `getElementById`.
- Using `addEventListener` for the `submit` event.
- Basic conditional logic for form validation.