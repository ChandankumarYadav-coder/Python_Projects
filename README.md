# ☕ Coffee Machine Project

A Python simulation of a coffee vending machine built using **Object-Oriented Programming (OOP)** principles. This project demonstrates how multiple classes can interact to model a real-world system — handling menus, resource management, and payments — in a clean, modular, and extensible way.

---

## 📌 Overview

This project simulates a coffee machine that:
- Displays a menu of available drinks
- Checks whether it has enough resources (water, milk, coffee) to make a drink
- Processes payment for the order
- Deducts resources and updates profit once a drink is successfully made

It was built primarily as a learning exercise to practice core OOP concepts in Python.

---

## 🎯 Objectives

- Practice OOP concepts such as classes, objects, attributes, and methods
- Build a system that mimics a real coffee machine with menu items, resource management, and payment handling
- Showcase clean code structure and logical flow for beginners learning Python OOP

---

## 🛠️ Project Structure

The project is organized into four main classes, each with a single responsibility:

### 1. `MenuItem`
Represents a single drink (e.g., latte, espresso).

**Attributes:** `name`, `cost`, `ingredients`

```python
latte = MenuItem("latte", 1.5, {"water": 100, "coffee": 16})
```

### 2. `Menu`
Stores all available drinks.

**Methods:**
| Method | Description |
|---|---|
| `get_items()` | Returns all drink names |
| `find_drink(order_name)` | Finds a drink by name and returns a `MenuItem` object |

### 3. `CoffeeMaker`
Manages the machine's resources (water, milk, coffee).

**Methods:**
| Method | Description |
|---|---|
| `report()` | Prints current resource levels |
| `is_resource_sufficient(drink)` | Checks if enough ingredients are available |
| `make_coffee(order)` | Deducts ingredients when a drink is made |

### 4. `MoneyMachine`
Handles payments and tracks profit.

**Methods:**
| Method | Description |
|---|---|
| `report()` | Prints total money earned |
| `make_payment(cost)` | Processes payment and returns success/failure |

---

## 🔄 Workflow

1. The user selects a drink from the menu.
2. The machine checks if resources are sufficient.
3. If sufficient, payment is processed.
4. On successful payment, the coffee is made and resources are updated.
5. Reports can be generated at any time to check resources and profit.

---

## 📂 Design Thought Process

- **Modularity** — Each class has a single responsibility, making the code easier to maintain.
- **Scalability** — New drinks can be added by simply extending the `Menu`.
- **Realism** — The program mimics how an actual coffee machine works: checking resources, handling payments, and updating inventory.
- **Learning Focus** — Built to help learners understand how OOP models real-world systems.

---

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/coffee-machine.git
   ```
2. Navigate to the project folder:
   ```bash
   cd coffee-machine
   ```
3. Run the program:
   ```bash
   python main.py
   ```

---

## 📈 Future Improvements

- [ ] Add a GUI interface for better user interaction
- [ ] Integrate with a database to store sales history
- [ ] Implement unit tests for each class
- [ ] Extend the payment system to support multiple payment methods

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repo, open issues, or submit pull requests to help improve this project.

---

## 📄 License

This project is open source and available for learning and personal use. Add a license file (e.g., MIT) if you plan to distribute or accept contributions formally.
