/*
 * Click nbfs://nbhost/SystemFileSystem/Templates/Licenses/license-default.txt to change this license
 * Click nbfs://nbhost/SystemFileSystem/Templates/Classes/Main.java to edit this template
 */
package quickchatpoe_part1login.registration;

/**
 *
 * @author Student
 */
import java.util.regex.Pattern;
import java.util.Scanner;

public class QuickChatPOE_Part1LoginRegistration {

    public String username; 
    public String password;
    public String firstName;
    public String lastName;
    public String cellNumber; 

    // Username check
    public boolean checkUserName(String username) {
        return username.contains("_") && username.length() <= 5;
    }

    // Password check
    public boolean checkPasswordComplexity(String password) {
        boolean hasUpper = !password.equals(password.toLowerCase());
        boolean hasDigit = password.matches(".*\\d.*");
        boolean hasSpecial = password.matches(".*[!@#$%^&*()].*");
        
        return password.length() >= 8 && hasUpper && hasDigit && hasSpecial;
    }

    // SA phone number check
    public boolean checkCellPhoneNumber(String cellNumber) {
        return Pattern.matches("^\\+27\\d{9}$", cellNumber);
    }

    // Register user
    public String registerUser(String username, String password, String firstName, String lastName, String cellNumber) {

        if (!checkUserName(username)) {
            return "Invalid username format.";
        }  
        
        if (!checkPasswordComplexity(password)) {
            return "Invalid password format.";
        }

        this.username = username;
        this.password = password;
        this.firstName = firstName;
        this.lastName = lastName;
        this.cellNumber = cellNumber;
        
        return "Registration successful!";
    }

    // Login
    public boolean loginUser(String enteredUser, String enteredPass) {
        return enteredUser.equals(this.username) && enteredPass.equals(this.password);
    }

    public String returnLoginStatus(boolean isLoggedIn) {
        if (isLoggedIn) {
            return "Welcome " + firstName + " " + lastName;
        } else {
            return "Login failed.";
        }
    }

    // MAIN METHOD
    public static void main(String[] args) {
        Scanner input = new Scanner(System.in);
        QuickChatPOE_Part1LoginRegistration system = new QuickChatPOE_Part1LoginRegistration();

        System.out.println("--- Register ---");

        System.out.print("First Name: ");
        String fName = input.nextLine();

        System.out.print("Last Name: ");
        String lName = input.nextLine();

        System.out.print("Username: ");
        String user = input.nextLine();

        System.out.print("Password: ");
        String pass = input.nextLine();

        System.out.print("Cell (+27...): ");
        String cell = input.nextLine();

        String result = system.registerUser(user, pass, fName, lName, cell);
        System.out.println(result);

        if (!system.checkCellPhoneNumber(cell)) {
            System.out.println("Invalid phone number.");
            return;
        }

        System.out.println("\n--- Login ---");

        System.out.print("Username: ");
        String loginUser = input.nextLine();

        System.out.print("Password: ");
        String loginPass = input.nextLine();

        boolean success = system.loginUser(loginUser, loginPass);
        System.out.println(system.returnLoginStatus(success));
        
        //References
        //Reddy, N. (Telusko) (2014–present) Telusko YouTube channel. Available at: https://www.youtube.com/@Telusko
        //Hamedani, M. (Programming with Mosh) (2014–present) Programming with Mosh YouTube channel. Available at: https://www.youtube.com/@programmingwithmosh
        //Kothagal, K. (Java Brains) (2011–present) Java Brains YouTube channel. Available at: https://www.youtube.com/@JavaBrainsChannel
    }
}
