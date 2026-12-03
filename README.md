# 💄 Makeup Store Management 🛍️

![Banner](banner.png)

## 📖 Overview

Makeup Store Management is a Python command-line application for managing cosmetic products.

This project is based on the original repository created by Rumaisas-islam:

**Original repository:** https://github.com/Rumaisas-islam/makeup-store

**Improved repository:** https://github.com/Dokyung-unr/makeup-store

The program allows users to add, search, edit, delete, and view products. Product information is stored in `record.txt`.

I selected this project because I wanted to improve some of its existing features and practice using Git and GitHub.

---

## ✨ Features

The original program includes:

- Adding new products
- Searching by product name or company
- Editing and deleting products
- Viewing product names and details
- Saving product information in a text file
- Creating backups before editing or deleting

### Improvements Made

**1. Partial Product Search**

The original program required users to enter the full product or company name when searching.

I updated the `search_product()` method so users can search with only part of a name.

For example, searching for `lip` now finds `lipstick`.

**2. Decimal Price Support**

Previously, the program accepted only whole-number prices.

I updated the price validation in `add_product()` and `edit_product()` to accept decimal values.

For example:
- `15.99` is accepted.
- `20` is stored as `20.00`.
- Negative prices and invalid inputs are rejected.

**3. Product Price Sorting**

I added a new `sort_products_by_price()` method and an additional menu option.

Users can now sort products:
- `low`: Lowest to highest price
- `high`: Highest to lowest price

This feature displays the products in sorted order without changing the original records.

---

## 📂 Project Structure

```text
makeup-store/
├── app.py
├── record.txt
├── sample.txt
├── banner.png
├── LICENSE
├── README.md
├── tests/
│   └── test_makeupworld.py
└── .gitignore
```

`app.py` contains the main program, and `tests/test_makeupworld.py` contains the existing automated tests.

---

## 🚀 Installation and Usage

**1. Clone the improved repository**

```bash
git clone https://github.com/Dokyung-unr/makeup-store.git
cd makeup-store
```

**2. Run the program**

```bash
python3 app.py
```

**3. Select a menu option**

```text
1. Add product
2. Search product
3. Delete Product
4. Edit product
5. List all product names
6. List all products
7. Sort products by price
8. Exit
```

---

## 🧪 Testing

I tested the program manually after implementing the improvements.

| Feature | Test | Result |
|---|---|---|
| Partial Search | Search `lip` to find `lipstick` | Passed |
| Decimal Prices | Enter `15.99` as a price | Passed |
| Whole-number Prices | Enter `20` and verify `20.00` | Passed |
| Price Validation | Enter `-10` | Passed |
| Price Sorting | Sort products from low to high | Passed |
| Price Sorting | Sort products from high to low | Passed |
| Invalid Sorting Option | Enter `abc` | Passed |
| Product Editing | Update a product with a decimal price | Passed |

### Automated Tests

The project uses `pytest`.

To run the existing tests:

```bash
python3 -m pip install pytest
python3 -m pytest tests/ -v
```

The four existing automated tests passed:

- `test_add_product`
- `test_search_product`
- `test_delete_product`
- `test_edit_product`

**Result: 4 passed**

The new improvements were also tested manually. Separate automated tests for the new features have not been added.

---

## ⚠️ Known Limitations

- Product information is stored in a text file instead of a database.
- The program allows multiple products with the same name.
- Product editing requires entering all product details again.
- The program is designed for terminal use and does not have a graphical interface.

---

## 🤖 AI Tool Usage and Reflection

I used ChatGPT to help me understand some parts of the existing Python code and get suggestions for implementing the improvements.

ChatGPT helped me with regular expressions for partial searching, decimal price validation, and the price sorting function. I reviewed the suggested code and tested the functions in VS Code.

I also used ChatGPT for troubleshooting Git commands and organizing the documentation.

Through this project, I learned more about working with an existing Python repository, using separate Git branches, creating pull requests, and merging changes into the main branch.

---

## 📜 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

## 🙌 Credits

**Original author:** [Rumaisas-islam](https://github.com/Rumaisas-islam)

**Improvements by:** Dokyung Euh