# Bank Management System
#include <iostream>
#include <fstream>
#include <string>

using namespace std;

class BankAccount {
private:
    int accountNumber;
    string name;
    float balance;

public:

    // Create Account
    void createAccount() {

        cout << "\nEnter Account Number: ";
        cin >> accountNumber;

        cin.ignore();

        cout << "Enter Customer Name: ";
        getline(cin, name);

        cout << "Enter Initial Balance: ";
        cin >> balance;

        saveToFile();

        cout << "\nAccount Created Successfully!\n";
    }

    // Deposit Money
    void depositMoney() {

        float amount;

        cout << "\nEnter Amount to Deposit: ";
        cin >> amount;

        balance += amount;

        cout << "Deposit Successful!\n";
        cout << "Updated Balance: " << balance << endl;
    }

    // Withdraw Money
    void withdrawMoney() {

        float amount;

        cout << "\nEnter Amount to Withdraw: ";
        cin >> amount;

        if(amount > balance) {

            cout << "Insufficient Balance!\n";

        } else {

            balance -= amount;

            cout << "Withdrawal Successful!\n";
            cout << "Remaining Balance: " << balance << endl;
        }
    }

    // Display Account Details
    void displayAccount() {

        cout << "\n===== ACCOUNT DETAILS =====\n";

        cout << "Account Number : " << accountNumber << endl;
        cout << "Customer Name  : " << name << endl;
        cout << "Balance        : " << balance << endl;
    }

    // Save Data to File
    void saveToFile() {

        ofstream file("accounts.txt", ios::app);

        if(file.is_open()) {

            file << accountNumber << endl;
            file << name << endl;
            file << balance << endl;

            file.close();

        } else {

            cout << "Error Opening File!\n";
        }
    }

    // Read File Data
    void readFileData() {

        ifstream file("accounts.txt");

        string line;

        cout << "\n===== STORED ACCOUNT DATA =====\n";

        if(file.is_open()) {

            while(getline(file, line)) {

                cout << line << endl;
            }

            file.close();

        } else {

            cout << "No File Found!\n";
        }
    }
};

int main() {

    BankAccount account;

    int choice;

    do {

        cout << "\n===================================";
        cout << "\n      BANK MANAGEMENT SYSTEM";
        cout << "\n===================================\n";

        cout << "1. Create Account\n";
        cout << "2. Deposit Money\n";
        cout << "3. Withdraw Money\n";
        cout << "4. Display Account\n";
        cout << "5. View Saved File Data\n";
        cout << "6. Exit\n";

        cout << "\nEnter Your Choice: ";
        cin >> choice;

        switch(choice) {

            case 1:
                account.createAccount();
                break;

            case 2:
                account.depositMoney();
                break;

            case 3:
                account.withdrawMoney();
                break;

            case 4:
                account.displayAccount();
                break;

            case 5:
                account.readFileData();
                break;

            case 6:
                cout << "\nThank You for Using the System!\n";
                break;

            default:
                cout << "\nInvalid Choice! Try Again.\n";
        }

    } while(choice != 6);

    return 0;
}