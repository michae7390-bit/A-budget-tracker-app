#include <iostream>
#include <vector>
#include <string>
#include <iomanip>

using namespace std;

// Class to represent a single Expense
class Expense {
public:
    string category;
    double amount;

    Expense(string cat, double amt) : category(cat), amount(amt) {}
};

// Class to manage the Budget Tracker logic
class BudgetTracker {
private:
    vector<Expense> expenses;

public:
    void addExpense(string category, double amount) {
        expenses.push_back(Expense(category, amount));
        cout << "Expense added successfully!\n";
    }

    void showSummary() {
        double total = 0;
        cout << "\n--- Monthly Summary ---\n";
        for (const auto& e : expenses) {
            cout << left << setw(15) << e.category << ": $" << fixed << setprecision(2) << e.amount << endl;
            total += e.amount;
        }
        cout << "-----------------------\n";
        cout << "Total Spent: $" << total << endl;
    }
};

int main() {
    BudgetTracker myTracker;
    int choice;
    
    while (true) {
        cout << "\n1. Add Expense\n2. View Summary\n3. Exit\nChoose an option: ";
        cin >> choice;

        if (choice == 1) {
            string cat;
            double amt;
            cout << "Enter Category (e.g., Food): ";
            cin >> cat;
            cout << "Enter Amount: ";
            cin >> amt;
            myTracker.addExpense(cat, amt);
        } else if (choice == 2) {
            myTracker.showSummary();
        } else if (choice == 3) {
            break;
        } else {
            cout << "Invalid choice. Try again.\n";
        }
    }

    return 0;
}
