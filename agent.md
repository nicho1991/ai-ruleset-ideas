# AI Coding Standards: Rails Modular Architecture

## 1. Core Architectural Philosophy
* **Encapsulation First:** No business logic in Models or Controllers.
* **Low Coupling:** Every feature must be broken down into small, swappable units (Services, Components, Concerns).
* **Context Optimization:** Keep files small (ideally < 100 lines) to ensure they fit perfectly within AI context windows for high-accuracy editing.

---

## 2. The Logic Layer: Service Objects
All business logic, external API interactions, and complex data mutations must reside in `app/services`.

* **Single Responsibility:** One service = One specific business action (e.g., `process_stripe_webhook.rb`).
* **Interface:** Every service must inherit from `ApplicationService` and respond to a single public method: `.call`.
* **Return Values:** Services must return a standardized `Result` object containing `success?`, `data`, and `errors`.
* **No Callbacks:** Do not use ActiveRecord callbacks (`after_save`, etc.) for business logic. Trigger services from the Controller or a Parent Service instead.

---

## 3. The Data Layer: Slim Models & Concerns
* **Models:** Limited strictly to database associations, basic validations, and simple scopes.
* **Concerns:** Move reusable, cross-model logic (e.g., `Taggable`, `Archivable`) to `app/models/concerns`. 
* **State Management:** For complex state transitions, use a State Machine or a Service, not nested `if/else` inside the model.

---

## 4. The View Layer: The "Dumb" View
To ensure views remain durable and logic-free:
* **No Database Queries:** Views must never call `.where`, `.find`, or `.order`. All data must be prepared by the Controller or Service.
* **ViewComponents:** Use the `view_component` gem for any UI element with logic (conditionals, loops).
* **Presenters:** Use `app/presenters` for data formatting (e.g., `user.display_name`, `order.formatted_currency`).
* **Logic Threshold:** If a template requires an `if/else` with more than two branches, it **must** be moved into a `ViewComponent` Ruby class.

---

## 5. Testing Protocol (TDD)
**The AI must provide/update tests for every code change.**
* **Service Specs:** Unit test every service in `spec/services`. Mock all external dependencies.
* **Component Specs:** Use `render_inline` to test ViewComponents in isolation.
* **Strict Isolation:** Tests should not rely on a bloated `seeds.rb`; use `FactoryBot` to build specific state for each test.

---

## 6. AI Workflow Instructions
1.  **Draft the Contract:** Before coding, propose the Service inputs and the ViewComponent properties.
2.  **Define the Test:** Write the RSpec file (the "Spec") before the implementation.
3.  **Implement:** Write the Ruby code to satisfy the tests.
4.  **Audit:** Final check: "Did any business logic leak into the Model or View?" If yes, refactor.

---

## 7. Prohibited Patterns
* ❌ **No Logic in HTML:** No calculations or complex conditionals in `.erb` or `.slim`.
* ❌ **No Side Effects in Models:** Models should not send emails or hit APIs.
* ❌ **No Global State:** Avoid `Current.user` inside Services; pass the user as an explicit argument.
* ❌ **No Hardcoded Strings:** Use `I18n` (`config/locales/`) for all user-facing text.
