/*the first code was bad because the attributes of the class were public so it could be changed anywhere and the second reason because in transferring it didnt check if the account balance can do the transer*/

public class BankAccount {

    private String accountHolder;
    private double balance;

    public BankAccount(String accountHolder, double balance) {
        this.accountHolder = accountHolder;
        this.balance = balance;
    }

    public double getBalance() {
        return balance;
    }

    public String getAccountHolder() {
        return accountHolder;
    }

    public boolean transfer(BankAccount receiver, double amount) {

        if (amount <= balance) {
            balance -= amount;
            receiver.balance += amount;
            return true;
        }

/*second code was bad because the balance and username were public also and the check for the validation of the transer wasnt written in the class so this lead to code duplication*/

public class BankAccount {

    private String owner;
    private double balance;

    public BankAccount(String owner,double balance){
        this.owner = owner;
        this.balance = balance;
    }

    public boolean transfer(BankAccount receiver,double amount){

        if(balance >= amount){
            balance -= amount;
            receiver.balance += amount;
            return true;
        }

        return false;
    }

    public double getBalance(){
        return balance;
    }
}

/*again the attributes were public and checking if the item was instock or not wasnt written in the class so this lead to code duplication*/

public class Product {

    private int price;
    private boolean inStock;

    public Product(int price, boolean inStock){
        this.price = price;
        this.inStock = inStock;
    }

    public int getPrice(){
        return price;
    }

    public boolean isInStock(){
        return inStock;
    }
}
        return false;
    }
}
