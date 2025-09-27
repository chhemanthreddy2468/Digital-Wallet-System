# Digital-Wallet-System
import java.util.*;

abstract class Account {
    protected final long accountId;
    protected String holderName;
    protected double balance;
    public Account(long accountId, String holderName, double balance) {
        this.accountId = accountId;
        this.holderName = holderName;
        this.balance = balance;
    }
    public abstract boolean transfer(Account to, double amt, String pin) throws Exception;
    public double getBalance() { return balance; }
    public String getHolderName() { return holderName; }
    public long getAccountId() { return accountId; }
}

final class DigitalWallet extends Account {
    private final String pin;
    private static int walletCount = 0;
    private final List<Transaction> transactions = new ArrayList<>();
    public DigitalWallet(long id, String name, double balance, String pin) {
        super(id, name, balance);
        this.pin = pin;
        walletCount++;
    }
    @Override
    public boolean transfer(Account to, double amt, String inputPin) throws Exception {
        if (!(to instanceof DigitalWallet))
            throw new IllegalArgumentException("Recipient must be a DigitalWallet");
        if (!this.pin.equals(inputPin))
            throw new SecurityException("Invalid PIN");
        if (amt <= 0 || amt > this.balance)
            throw new IllegalArgumentException("Insufficient Balance");
        this.balance -= amt;
        ((DigitalWallet) to).balance += amt;
        Transaction t = new Transaction(this.accountId, to.accountId, amt);
        transactions.add(t);
        ((DigitalWallet) to).transactions.add(t);
        return true;
    }
    public List<Transaction> getTransactions() {
        return Collections.unmodifiableList(transactions);
    }
    public static int getWalletCount() { return walletCount; }
}

class Transaction {
    private final long fromId;
    private final long toId;
    private final double amount;
    private final Date timestamp = new Date();
    public Transaction(long from, long to, double amt) {
        this.fromId = from;
        this.toId = to;
        this.amount = amt;
    }
    public String toString() {
        return "From: " + fromId + ", To: " + toId + ", Amt: " + amount + ", Date: " + timestamp;
    }
}

class WalletManager {
    private final Map<Long, DigitalWallet> walletMap = new HashMap<>();
    private long lastId = 0;
    public DigitalWallet createWallet(String name, double balance, String pin) {
        lastId++;
        DigitalWallet wallet = new DigitalWallet(lastId, name, balance, pin);
        walletMap.put(lastId, wallet);
        System.out.println("Wallet created with ID: " + lastId);
        return wallet;
    }
    public DigitalWallet getWallet(long id) {
        return walletMap.get(id);
    }
    public void showTransactionHistory(long id) {
        DigitalWallet wallet = walletMap.get(id);
        if (wallet == null) {
            System.out.println("Wallet not found.");
        } else {
            System.out.println("Transactions for Wallet ID " + id + ":");
            for (Transaction t : wallet.getTransactions()) {
                System.out.println(t);
            }
        }
    }
    public void showAllWallets() {
        if(walletMap.isEmpty()) {
            System.out.println("No wallets created yet.");
            return;
        }
        System.out.println("Existing Wallets:");
        for(DigitalWallet wallet : walletMap.values()) {
            System.out.println("ID: " + wallet.getAccountId() + ", Name: " + wallet.getHolderName() + ", Balance: " + wallet.getBalance());
        }
    }
}

public class InteractiveDigitalWallet {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        WalletManager manager = new WalletManager();
        boolean exit = false;

        while (!exit) {
            System.out.println("\n--- Digital Wallet System ---");
            System.out.println("1. Create Wallet");
            System.out.println("2. Transfer Money");
            System.out.println("3. Show Wallet Transactions");
            System.out.println("4. Show All Wallets");
            System.out.println("5. Exit");
            System.out.print("Choose an option: ");
            int choice = 0;
            try {
                choice = Integer.parseInt(sc.nextLine());
            } catch (Exception e) {
                System.out.println("Invalid input. Enter number 1-5.");
                continue;
            }

            try {
                switch (choice) {
                    case 1:
                        System.out.print("Enter Name: ");
                        String name = sc.nextLine();
                        System.out.print("Enter Initial Balance: ");
                        double balance = Double.parseDouble(sc.nextLine());
                        System.out.print("Set 4-digit PIN: ");
                        String pin = sc.nextLine();
                        manager.createWallet(name, balance, pin);
                        break;

                    case 2:
                        manager.showAllWallets();
                        System.out.print("Enter From Wallet ID: ");
                        long fromId = Long.parseLong(sc.nextLine());
                        System.out.print("Enter To Wallet ID: ");
                        long toId = Long.parseLong(sc.nextLine());
                        System.out.print("Enter Amount to Transfer: ");
                        double amt = Double.parseDouble(sc.nextLine());
                        System.out.print("Enter PIN for From Wallet: ");
                        String inputPin = sc.nextLine();

                        DigitalWallet fromWallet = manager.getWallet(fromId);
                        DigitalWallet toWallet = manager.getWallet(toId);
                        if (fromWallet == null || toWallet == null) {
                            System.out.println("Invalid wallet ID(s).");
                            break;
                        }
                        fromWallet.transfer(toWallet, amt, inputPin);
                        System.out.println("Transfer successful.");
                        break;

                    case 3:
                        System.out.print("Enter Wallet ID to view transactions: ");
                        long walletId = Long.parseLong(sc.nextLine());
                        manager.showTransactionHistory(walletId);
                        break;

                    case 4:
                        manager.showAllWallets();
                        break;

                    case 5:
                        exit = true;
                        System.out.println("Exiting...");
                        break;

                    default:
                        System.out.println("Invalid choice. Enter number 1-5.");
                }
            } catch (Exception e) {
                System.out.println("Error: " + e.getMessage());
            }
        }
        sc.close();
    }
}
