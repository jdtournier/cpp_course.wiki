# ⚠️ UNDER CONSTRUCTION ⚠️

---

---



# Class Templates

- Concept and Motivation: Applying the generic principle to data structures (e.g., creating a generic `Pair` or a simplified `Vector` that can hold any data type).

- Defining Class Templates:
  - Placing the `template <typename T>` prefix before the class definition.
  - Using the type parameter `T` within the class definition for data members and methods.

- Instantiating Class Templates:
  - Creating objects by explicitly specifying the type upon declaration (e.g., `Pair<std::string, int> user_data;`).
  - Templates with Multiple Parameters: Using multiple type parameters (e.g., `template <typename T1, typename T2>`).
