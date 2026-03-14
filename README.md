import java.util.ArrayList;
import java.util.Scanner;

class BankAccount {
    private String name;
    private int accountNumber;
    private double balance;
    private ArrayList<String> transactions;
    private static int counter = 1001;

    public BankAccount(String name, double initialDeposit) {
        this.name = name;
        this.balance = initialDeposit;
        this.accountNumber = counter++;
        this.transactions = new ArrayList<>();
        transactions.add("Account opened with Rs." + initialDeposit);
    }

    public void deposit(double amount) {
        if (amount <= 0) {
            System.out.println("Invalid amount!");
            return;
        }
        balance += amount;
        transactions.add("Deposited: Rs." + amount);
        System.out.println("Rs." + amount + " deposited. New Balance: Rs." + balance);
    }

    public void withdraw(double amount) {
        if (amount <= 0) {
            System.out.println("Invalid amount!");
        } else if (amount > balance) {
            System.out.println("Insufficient balance!");
        } else {
            balance -= amount;
            transactions.add("Withdrawn: Rs." + amount);
            System.out.println("Rs." + amount + " withdrawn. New Balance: Rs." + balance);
        }
    }

    public void checkBalance() {
        System.out.println("Account Holder : " + name);
        System.out.println("Account Number : " + accountNumber);
        System.out.println("Balance        : Rs." + balance);
    }

    public void printStatement() {
        System.out.println("\n--- Transaction History ---");
        for (String t : transactions) {
            System.out.println("  " + t);
        }
        System.out.println("---------------------------");
    }

    public int getAccountNumber() { return accountNumber; }
    public String getName() { return name; }
}

public class Main {

    static Scanner sc = new Scanner(System.in);
    static ArrayList<BankAccount> accounts = new ArrayList<>();

    public static void main(String[] args) {
        System.out.println("=== Simple Bank Management System ===");

        int choice;
        do {
            System.out.println("\n1. Create Account");
            System.out.println("2. Deposit");
            System.out.println("3. Withdraw");
            System.out.println("4. Check Balance");
            System.out.println("5. Transaction History");
            System.out.println("6. Exit");
            System.out.print("Enter choice: ");
            choice = sc.nextInt();

            switch (choice) {
                case 1:
                    System.out.print("Enter your name: ");
                    sc.nextLine();
                    String name = sc.nextLine();
                    System.out.print("Enter initial deposit: Rs.");
                    double deposit = sc.nextDouble();
                    BankAccount acc = new BankAccount(name, deposit);
                    accounts.add(acc);
                    System.out.println("Account created! Your account number is: " + acc.getAccountNumber());
                    break;

                case 2:
                    BankAccount a2 = findAccount();
                    if (a2 != null) {
                        System.out.print("Enter deposit amount: Rs.");
                        a2.deposit(sc.nextDouble());
                    }
                    break;

                case 3:
                    BankAccount a3 = findAccount();
                    if (a3 != null) {
                        System.out.print("Enter withdrawal amount: Rs.");
                        a3.withdraw(sc.nextDouble());
                    }
                    break;

                case 4:
                    BankAccount a4 = findAccount();
                    if (a4 != null) a4.checkBalance();
                    break;

                case 5:
                    BankAccount a5 = findAccount();
                    if (a5 != null) a5.printStatement();
                    break;

                case 6:
                    System.out.println("Thank you for using our bank. Goodbye!");
                    break;

                default:
                    System.out.println("Invalid choice! Try again.");
            }

        } while (choice != 6);
    }

    static BankAccount findAccount() {
        System.out.print("Enter account number: ");
        int num = sc.nextInt();
        for (BankAccount a : accounts) {
            if (a.getAccountNumber() == num) return a;
        }
        System.out.println("Account not found!");
        return null;
    }
}
