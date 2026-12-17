# SauceDemo E2E QA Automation Suite (Cypress)

End-to-end (E2E) UI automation test suite built with **Cypress** and **JavaScript** to validate core user flows on [SauceDemo](https://www.saucedemo.com/).

## Covered Test Scenarios (6 E2E Tests)
1. **Invalid Login Validation:** Verifies that incorrect credentials display the expected error message.
2. **Standard User Login:** Confirms successful authentication and redirection to the inventory page.
3. **Add to Cart:** Adds a product to the cart and verifies the cart badge count and cart contents.
4. **Remove from Cart:** Removes an item from the cart and checks that the cart and badge update properly.
5. **End-to-End Checkout Flow:** Completes the full checkout process and verifies the order confirmation message.
6. **Logout:** Opens the navigation menu, logs out, and confirms redirection back to the login page.

## Tech Stack
- **Automation Framework:** Cypress
- **Language:** JavaScript
- **Runtime / Package Manager:** Node.js & npm
- **Target Application:** SauceDemo (`https://www.saucedemo.com/`)

## Project Structure
- `cypress/e2e/spec.cy.js` — Main E2E test suite (6 scenarios)
- `package.json` — Project dependencies and scripts
- `README.md` — Project documentation

## How to Run Locally
1. Clone the repository:
   `git clone https://github.com/anetapacolli2006-spec/saucedemo-cypress-qa.git`
   `cd saucedemo-cypress-qa`
2. Install dependencies:
   `npm install`
3. Run tests in interactive mode (Cypress UI):
   `npx cypress open`
   Select **E2E Testing**, choose your browser, and click `spec.cy.js`.
4. Run tests in headless mode (terminal):
   `npx cypress run`

## Author
**Aneta Pacolli**
