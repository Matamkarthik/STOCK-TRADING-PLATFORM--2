import java.util.*;
import java.io.*;

// Room class for categorization and availability
class Room {
    int id;
    String category;
    boolean available;

    Room(int id, String category) {
        this.id = id;
        this.category = category;
        this.available = true;
    }
}

// Booking class to hold reservation info
class Booking {
    int bookingId;
    int roomId;
    String customerName;

    Booking(int bookingId, int roomId, String customerName) {
        this.bookingId = bookingId;
        this.roomId = roomId;
        this.customerName = customerName;
    }
}

public class HotelReservationSystem {
    static ArrayList<Room> rooms = new ArrayList<>();
    static ArrayList<Booking> bookings = new ArrayList<>();
    static int nextBookingId = 1;

    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        initializeRooms();

        while (true) {
            System.out.println("
1. Search Rooms
2. Book Room
3. Cancel Booking
4. View Bookings
5. Exit");
            int choice = sc.nextInt();
            sc.nextLine(); // consume newline

            switch (choice) {
                case 1:
                    searchRooms();
                    break;
                case 2:
                    bookRoom(sc);
                    break;
                case 3:
                    cancelBooking(sc);
                    break;
                case 4:
                    viewBookings();
                    break;
                case 5:
                    saveData();
                    System.exit(0);
            }
        }
    }

    static void initializeRooms() {
        rooms.add(new Room(101, "Standard"));
        rooms.add(new Room(102, "Standard"));
        rooms.add(new Room(201, "Deluxe"));
        rooms.add(new Room(202, "Deluxe"));
        rooms.add(new Room(301, "Suite"));
    }

    static void searchRooms() {
        System.out.println("Available Rooms:");
        for (Room r : rooms) {
            if (r.available)
                System.out.println("Room " + r.id + " - " + r.category);
        }
    }

    static void bookRoom(Scanner sc) {
        System.out.print("Enter Room ID: ");
        int roomId = sc.nextInt();
        sc.nextLine();
        System.out.print("Enter your name: ");
        String name = sc.nextLine();
        for (Room r : rooms) {
            if (r.id == roomId && r.available) {
                r.available = false;
                bookings.add(new Booking(nextBookingId++, roomId, name));
                System.out.println("Booking successful! Payment simulated.");
                return;
            }
        }
        System.out.println("Room not available.");
    }

    static void cancelBooking(Scanner sc) {
        System.out.print("Enter Booking ID to cancel: ");
        int id = sc.nextInt();
        sc.nextLine();
        Iterator<Booking> it = bookings.iterator();
        while (it.hasNext()) {
            Booking b = it.next();
            if (b.bookingId == id) {
                for (Room r : rooms) {
                    if (r.id == b.roomId)
                        r.available = true;
                }
                it.remove();
                System.out.println("Booking cancelled.");
                return;
            }
        }
        System.out.println("Booking ID not found.");
    }

    static void viewBookings() {
        System.out.println("Current Bookings:");
        for (Booking b : bookings) {
            System.out.println("Booking ID: " + b.bookingId + ", Room: " + b.roomId + ", Customer: " + b.customerName);
        }
    }

    // For simple file I/O operations to save bookings and rooms, can be extended
    static void saveData() {
        // Save to file code here (optional based on spec)
    }
}
