import json
from pathlib import Path

FILE = Path("inventory.json")

def load_inventory():
    if FILE.exist():
        try:
            data = json.loads(FILE.read_text(encoding="utf-8"))
            return data if isinstance(data, list) else []
        except (json.JSONDecodeError, OSError):
            print("Warning: Could not read inventory file.")
    return []

def save_inventory(inventory):
    FILE.write_text(
        json.dumps(inventory, indent=4, ensure_ascii=False),
        encoding="utf-8"
    )

def find_product(inventory, product_id):
    for product in inventory:
        if product["id"] == product_id:
            return product
    return None

def add_product(inventory):
    product_id = input("Product ID: ").strip()

    if not product_id:
        print("Product ID cannot be empty.")
        return

    if find_product(inventory, product_id):
        print("This product ID already exists.")
        return

    name = input("Product name: ").strip()

    if not name:
        print("Product name cannot be empty.")
        return

    try:
        price = float(input("Price: "))
        quantity = int(input("Quantity: "))

        if price < 0 or quantity < 0:
            raise ValueError

    except ValueError:
        print("Enter a valid non-negative price and quantity.")
        return

    inventory.append({
        "id": product_id,
        "name": name,
        "price": price,
        "quantity": quantity
    })

    save_inventory(inventory)
    print("Product added successfully!")

def view_inventory(inventory):
    if not inventory:
        print("Inventory is empty.")
        return

    print("\n--- Inventory ---")

    for product in inventory:
        print(
            f"ID: {product['id']} | "
            f"Name: {product['name']} | "
            f"Price: ${product['price']:.2f} | "
            f"Stock: {product['quantity']}"
        )

def search_product(inventory):
    keyword = input("Enter product ID or name: ").strip().lower()

    results = [
        product for product in inventory
        if keyword in product["id"].lower()
        or keyword in product["name"].lower()
    ]

    if not results:
        print("No matching products found.")
        return

    for product in results:
        print(
            f"{product['id']} - {product['name']} "
            f"(${product['price']:.2f}), "
            f"Stock: {product['quantity']}"
        )

def update_product(inventory):
    product_id = input("Enter product ID: ").strip()
    product = find_product(inventory, product_id)

    if not product:
        print("Product not found.")
        return

    print("Leave a field empty to keep its current value.")

    name = input(f"New name [{product['name']}]: ").strip()
    price = input(f"New price [{product['price']}]: ").strip()
    quantity = input(
        f"New quantity [{product['quantity']}]: "
    ).strip()

    try:
        if name:
            product["name"] = name

        if price:
            new_price = float(price)
            if new_price < 0:
                raise ValueError
            product["price"] = new_price

        if quantity:
            new_quantity = int(quantity)
            if new_quantity < 0:
                raise ValueError
            product["quantity"] = new_quantity

    except ValueError:
        print("Invalid value. No changes were saved.")
        return

    save_inventory(inventory)
    print("Product updated successfully!")

def delete_product(inventory):
    product_id = input("Enter product ID to delete: ").strip()
    product = find_product(inventory, product_id)

    if not product:
        print("Product not found.")
        return

    inventory.remove(product)
    save_inventory(inventory)
    print("Product deleted successfully!")

def low_stock(inventory):
    try:
        limit = int(input("Show products with stock below: "))
        if limit < 0:
            raise ValueError
    except ValueError:
        print("Please enter a non-negative whole number.")
        return

    products = [
        product for product in inventory
        if product["quantity"] < limit
    ]

    if not products:
        print("No products below this stock level.")
        return

    print("\n--- Low Stock Products ---")
    for product in products:
        print(
            f"{product['name']} "
            f"(ID: {product['id']}) - "
            f"Remaining: {product['quantity']}"
        )

def main():
    inventory = load_inventory()

    while True:
        print("\n=== Inventory Manager ===")
        print("1. Add product")
        print("2. View inventory")
        print("3. Search product")
        print("4. Update product")
        print("5. Delete product")
        print("6. Check low stock")
        print("7. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_product(inventory)
        elif choice == "2":
            view_inventory(inventory)
        elif choice == "3":
            search_product(inventory)
        elif choice == "4":
            update_product(inventory)
        elif choice == "5":
            delete_product(inventory)
        elif choice == "6":
            low_stock(inventory)
        elif choice == "7":
            print("Goodbye!")
            break
        else:
            print("Invalid choice. Try again.")

if __name__ == "__main__":
    main()
