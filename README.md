# Restaurant Chain Management System (Java 2 - OOP)

```mermaid
classDiagram
    direction TB

    class RestaurantChain {
        -String chainName
        -Branch[] branches
        -int branchCount
        +addBranch(Branch b) void
        +findBranchById(int id) Branch
        +displayAllBranches() void
    }

    class Branch {
        -int branchId
        -String name
        -String location
        -Employee[] employees
        -int employeeCount
        -InventoryManager inventory
        -ParkingLot parkingLot
        -Menu menu
        +addEmployee(Employee e) boolean
        +findEmployeeById(int id) Employee
        +calculateTotalSalaries() double
        +printBranchSummary() void
    }

    class Employee {
        <<abstract>>
        #int id
        #String name
        #double baseSalary
        #double bonus
        +calculateTotalSalary()* double
        +displayInfo() void
    }

    class Chef {
        -String specialty
        -int mealsPrepared
        +calculateTotalSalary() double
        +displayInfo() void
    }

    class CashierEmployee {
        -int ordersProcessed
        +calculateTotalSalary() double
        +displayInfo() void
    }

    class DeliveryDriver {
        -String vehicleType
        -int deliveriesCount
        +calculateTotalSalary() double
        +displayInfo() void
    }

    class FoodItem {
        -int itemId
        -String name
        -double quantity
        -String unit
        -double minThreshold
        +addStock(double amount) void
        +useStock(double amount) boolean
        +isLowStock() boolean
        +displayItem() void
    }

    class ImportedItem {
        -String originCountry
        -String shipmentNumber
        -double importCost
        +displayItem() void
    }

    class InventoryManager {
        -FoodItem[] items
        -int itemCount
        +addFoodItem(FoodItem item) boolean
        +findItemById(int id) FoodItem
        +restockItem(int id, double amount) boolean
        +showLowStockAlerts() void
        +displayAllInventory() void
    }

    class ParkingSpot {
        -int spotNumber
        -boolean isOccupied
        -String carPlateNumber
        +parkCar(String plateNumber) boolean
        +freeSpot() void
    }

    class ParkingLot {
        -ParkingSpot[] spots
        +parkVehicle(String plateNumber) boolean
        +removeVehicle(String plateNumber) boolean
        +getAvailableSpotsCount() int
        +displayParkingStatus() void
    }

    class MenuItem {
        -int id
        -String name
        -String category
        -double price
        +displayMenuItem() void
    }

    class Menu {
        -MenuItem[] items
        -int itemCount
        +addMenuItem(MenuItem item) boolean
        +findMenuItemById(int id) MenuItem
        +displayMenu() void
        +displayByCategory(String category) void
    }

    class OrderItem {
        -MenuItem item
        -int quantity
        +getSubtotal() double
    }

    class Order {
        -int orderId
        -OrderItem[] orderItems
        -int count
        -double taxRate
        -String paymentMethod
        +addItem(MenuItem item, int qty) boolean
        +calculateSubtotal() double
        +calculateTax() double
        +calculateTotal() double
        +printReceipt() void
    }

    class Main {
        +main(String[] args)$ void
        -seedSampleData()$ RestaurantChain
        -handleHRMenu(Scanner sc, Branch branch)$ void
        -handleInventoryMenu(Scanner sc, Branch branch)$ void
        -handleParkingMenu(Scanner sc, Branch branch)$ void
        -handleCashierMenu(Scanner sc, Branch branch)$ void
    }

    RestaurantChain "1" *-- "0..*" Branch : contains
    Branch "1" *-- "0..*" Employee : employs
    Branch "1" *-- "1" InventoryManager : has
    Branch "1" *-- "1" ParkingLot : has
    Branch "1" *-- "1" Menu : has

    Employee <|-- Chef : extends
    Employee <|-- CashierEmployee : extends
    Employee <|-- DeliveryDriver : extends

    FoodItem <|-- ImportedItem : extends
    InventoryManager "1" *-- "0..*" FoodItem : manages

    ParkingLot "1" *-- "1..*" ParkingSpot : contains

    Menu "1" *-- "0..*" MenuItem : contains
    Order "1" *-- "0..*" OrderItem : includes
    OrderItem "1" o-- "1" MenuItem : references

    Main ..> RestaurantChain : uses
    Main ..> Order : creates
