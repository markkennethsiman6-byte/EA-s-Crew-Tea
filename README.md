# EA-s-Crew-Tea
🌟 Simple and elegant milk tea shop website for EA's Crew Tea


import java.util.*;

public class MilkTeaBillingSystem {

    static class MilkTea {
        String name;
        double price;

        MilkTea(String name, double price) {
            this.name = name;
            this.price = price;
        }
    }

    static Map<Integer, MilkTea> menu = new HashMap<>();

    static {
        menu.put(1, new MilkTea("Classic Milk Tea", 80.0));
        menu.put(2, new MilkTea("Wintermelon", 90.0));
        menu.put(3, new MilkTea("Taro", 95.0));
        menu.put(4, new MilkTea("Matcha", 100.0));
    }

    static class OrderItem {
        MilkTea drink;
        int quantity;

        OrderItem(MilkTea drink, int quantity) {
            this.drink = drink;
            this.quantity = quantity;
        }

        double getTotal() {
            return drink.price * quantity;
        }
    }

    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);
        List<OrderItem> orders = new ArrayList<>();

        System.out.println("==== MILK TEA BILLING SYSTEM ====");

        while (true) {
            printMenu();
            System.out.print("Enter item number (or 0 to finish): ");
            int choice = scanner.nextInt();

            if (choice == 0) break;

            MilkTea selected = menu.get(choice);
            if (selected == null) {
                System.out.println("Invalid choice!");
                continue;
            }

            System.out.print("Enter quantity: ");
            int qty = scanner.nextInt();
            orders.add(new OrderItem(selected, qty));
        }

        printReceipt(orders);
    }

    static void printMenu() {
        System.out.println("\nAvailable Milk Teas:");
        for (Map.Entry<Integer, MilkTea> entry : menu.entrySet()) {
            MilkTea tea = entry.getValue();
            System.out.printf("%d. %-20s - ₱%.2f\n", entry.getKey(), tea.name, tea.price);
        }
    }

    static void printReceipt(List<OrderItem> orders) {
        double subtotal = 0;

        // ASCII Milk Tea Logo + Shop Name
        System.out.println("\n          ( (");
        System.out.println("           ) )");
        System.out.println("        ........");
        System.out.println("        |      |]");
        System.out.println("        \\      /");
        System.out.println("         `----'     EA's Crew Tea");
        System.out.println("       MILK TEA BILLING RECEIPT\n");

        for (OrderItem item : orders) {
            double total = item.getTotal();
            subtotal += total;
            System.out.printf("%-20s x%d = ₱%.2f\n", item.drink.name, item.quantity, total);
        }

        double tax = subtotal * 0.12;
        double total = subtotal + tax;

        System.out.println("-------------------------------");
        System.out.printf("Subtotal:           ₱%.2f\n", subtotal);
        System.out.printf("VAT (12%%):          ₱%.2f\n", tax);
        System.out.printf("TOTAL:              ₱%.2f\n", total);
        System.out.println("======= SALAMAT PO! ==========");
    }
}
