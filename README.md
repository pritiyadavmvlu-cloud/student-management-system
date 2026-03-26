import java.util.Scanner;

public class StudentResultManagement {

    public static void main(String[] args) {

        Scanner sc = new Scanner(System.in);

        String name;
        int sub1, sub2, sub3, sub4, sub5;
        int total;
        double percentage;
        char grade;

        // Input student name
        System.out.print("Enter Student Name: ");
        name = sc.nextLine();

        // Input marks
        System.out.print("Enter marks of Subject 1: ");
        sub1 = sc.nextInt();

        System.out.print("Enter marks of Subject 2: ");
        sub2 = sc.nextInt();

        System.out.print("Enter marks of Subject 3: ");
        sub3 = sc.nextInt();

        System.out.print("Enter marks of Subject 4: ");
        sub4 = sc.nextInt();

        System.out.print("Enter marks of Subject 5: ");
        sub5 = sc.nextInt();

        // Calculate total
        total = sub1 + sub2 + sub3 + sub4 + sub5;

        // Calculate percentage
        percentage = total / 5.0;

        // Calculate grade
        if (percentage >= 90)
            grade = 'A';
        else if (percentage >= 75)
            grade = 'B';
        else if (percentage >= 60)
            grade = 'C';
        else if (percentage >= 50)
            grade = 'D';
        else
            grade = 'F';

        // Display result
        System.out.println("\n--- Student Result ---");
        System.out.println("Student Name: " + name);
        System.out.println("Total Marks: " + total);
        System.out.println("Percentage: " + percentage + "%");
        System.out.println("Grade: " + grade);

        sc.close();
    }
}
