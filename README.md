# Contact-book
contacts = {}


def add_contact():
    name = input("Enter name: ").strip()
    phone = input("Enter phone number: ").strip()
    email = input("Enter email: ").strip()
    address = input("Enter address: ").strip()

    if name in contacts:
        print("Contact already exists!")
    else:
        contacts[name] = {
            "phone": phone,
            "email": email,
            "address": address
        }
        print("Contact added successfully.")


def view_contacts():
    if not contacts:
        print("No contacts to show.")
        return
    print("\nContact List:")
    for name, info in contacts.items():
        print(f"Name: {name}, Phone: {info['phone']}")
    print()


def search_contact():
    keyword = input("Search by name or phone: ").strip().lower()
    found = False
    for name, info in contacts.items():
        if keyword in name.lower() or keyword in info['phone']:
            print(f"\nName: {name}")
            print(f"Phone: {info['phone']}")
            print(f"Email: {info['email']}")
            print(f"Address: {info['address']}")
            found = True
    if not found:
        print("Contact not found.")


def update_contact():
    name = input("Enter the name of the contact to update: ").strip()
    if name in contacts:
        print("Leave field empty to keep the current value.")
        phone = input(f"New phone ({contacts[name]['phone']}): ").strip()
        email = input(f"New email ({contacts[name]['email']}): ").strip()
        address = input(f"New address ({contacts[name]['address']}): ").strip()

        if phone:
            contacts[name]['phone'] = phone
        if email:
            contacts[name]['email'] = email
        if address:
            contacts[name]['address'] = address

        print("Contact updated successfully.")
    else:
        print("Contact not found.")


def delete_contact():
    name = input("Enter the name of the contact to delete: ").strip()
    if name in contacts:
        confirm = input(f"Are you sure you want to delete {name}? (yes/no): ").strip().lower()
        if confirm == 'yes':
            del contacts[name]
            print("🗑️ Contact deleted.")
        else:
            print("Deletion canceled.")
    else:
        print("Contact not found.")


def show_menu():
    print("""
========= Contact Book =========
1. Add Contact
2. View All Contacts
3. Search Contact
4. Update Contact
5. Delete Contact
6. Exit
""")


while True:
    show_menu()
    choice = input("Choose an option (1-6): ").strip()

    if choice == '1':
        add_contact()
    elif choice == '2':
        view_contacts()
    elif choice == '3':
        search_contact()
    elif choice == '4':
        update_contact()
    elif choice == '5':
        delete_contact()
    elif choice == '6':
        print("👋 Exiting Contact Book. Goodbye!")
        break
    else:
        print("Invalid choice. Please try again.")
