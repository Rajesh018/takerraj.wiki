
// Name: ASHWINI KUMAR BUSI

// Course Name: ADVANCED PROGRAMMING CONCEPTS

// Course : MCIS 5103 Section: 33

// Stu ID: 9999 91446

//  This program Demonstrates MainClass of the project.


package Project_Ashwin;		// Declaration of Package

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;		// Declaration of Libraries
import java.text.ParseException;

public class MainClass {
	static BufferedReader reader;

	public static void main(String[] args) throws IOException, ParseException {
		System.out.println("\n------Welcome To Address Book Application------");
		PrintMenu();
		AddressBook addressBookObj = null;
		TakeUserChoice(addressBookObj);
	}

	static void PrintMenu() {
		System.out.println("\n1. Load from file");
		System.out.println("2. Save to file");
		System.out.println("3. Add an entry");
		System.out.println("4. Remove an entry");
		System.out.println("5. Edit an existing entry");
		System.out.println("6. Sort the address book");
		System.out.println("7. Search for a specific entry");
		System.out.println("8. quit");
		System.out.print("\nPlease choose what you would like to do with the database: ");
	}

	static void TakeUserChoice(AddressBook addressBookObj) throws IOException, ParseException {
		reader = new BufferedReader(new InputStreamReader(System.in));
		String choice = reader.readLine();
		switch (choice) {
		case "1":
			addressBookObj = FileOperations.ReadFile(addressBookObj);
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "2":
			if (addressBookObj != null)
				FileOperations.WriteFile(addressBookObj);
			else
				System.out.println("Error! No File loaded. Please load a file.\n");
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "3":
			if (addressBookObj != null) {
				addressBookObj.AddEntry();
			} else {
				System.out.print("Address Book is not loaded. Do you want to create new one?\nType 'y' or 'n': ");
				String input = reader.readLine().trim();
				if (input.equalsIgnoreCase("y")) {
					addressBookObj = new AddressBook();
					addressBookObj.AddEntry();
				}
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "4":
			if (addressBookObj != null)
				addressBookObj.RemoveEntry();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "5":
			if (addressBookObj != null)
				addressBookObj.EditEntry();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "6":
			if (addressBookObj != null)
				addressBookObj.SortAddressBook();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "7":
			String lastName;
			System.out.print("Please enter the last name: ");
			lastName = reader.readLine();
			if (addressBookObj != null) {
				String matchIndexes = addressBookObj.SearchEntry(lastName);
				String[] splittedIndexes = matchIndexes.split(",");
				int[] matchingIndexes = new int[splittedIndexes.length];
				for (int i = 0; i < splittedIndexes.length; i++) {
					matchingIndexes[i] = Integer.parseInt(splittedIndexes[i]);
				}
				String printMessage = "";
				for (int matchingIndex = 0; matchingIndex < matchingIndexes.length; matchingIndex++) {
					if (addressBookObj.phoneBook[matchingIndexes[matchingIndex]] != null && addressBookObj.matchFound) {
						printMessage += "\nFound:\n";
						printMessage += addressBookObj
								.PrintEntry(addressBookObj.phoneBook[matchingIndexes[matchingIndex]]);
					} else
						break;
				}
				System.out.println(printMessage);
			} else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "8":
			System.exit(0);
			break;
		}
	}
}

// Name: ASHWINI KUMAR BUSI

// Course Name: ADVANCED PROGRAMMING CONCEPTS

// Course : MCIS 5103 Section: 33

// Stu ID: 9999 91446

//  This program Demonstrates MainClass of the project.


package Project_Ashwin;		// Declaration of Package

import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;		// Declaration of Libraries
import java.text.ParseException;

public class MainClass {
	static BufferedReader reader;

	public static void main(String[] args) throws IOException, ParseException {
		System.out.println("\n------Welcome To Address Book Application------");
		PrintMenu();
		AddressBook addressBookObj = null;
		TakeUserChoice(addressBookObj);
	}

	static void PrintMenu() {
		System.out.println("\n1. Load from file");
		System.out.println("2. Save to file");
		System.out.println("3. Add an entry");
		System.out.println("4. Remove an entry");
		System.out.println("5. Edit an existing entry");
		System.out.println("6. Sort the address book");
		System.out.println("7. Search for a specific entry");
		System.out.println("8. quit");
		System.out.print("\nPlease choose what you would like to do with the database: ");
	}

	static void TakeUserChoice(AddressBook addressBookObj) throws IOException, ParseException {
		reader = new BufferedReader(new InputStreamReader(System.in));
		String choice = reader.readLine();
		switch (choice) {
		case "1":
			addressBookObj = FileOperations.ReadFile(addressBookObj);
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "2":
			if (addressBookObj != null)
				FileOperations.WriteFile(addressBookObj);
			else
				System.out.println("Error! No File loaded. Please load a file.\n");
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "3":
			if (addressBookObj != null) {
				addressBookObj.AddEntry();
			} else {
				System.out.print("Address Book is not loaded. Do you want to create new one?\nType 'y' or 'n': ");
				String input = reader.readLine().trim();
				if (input.equalsIgnoreCase("y")) {
					addressBookObj = new AddressBook();
					addressBookObj.AddEntry();
				}
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "4":
			if (addressBookObj != null)
				addressBookObj.RemoveEntry();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "5":
			if (addressBookObj != null)
				addressBookObj.EditEntry();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "6":
			if (addressBookObj != null)
				addressBookObj.SortAddressBook();
			else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "7":
			String lastName;
			System.out.print("Please enter the last name: ");
			lastName = reader.readLine();
			if (addressBookObj != null) {
				String matchIndexes = addressBookObj.SearchEntry(lastName);
				String[] splittedIndexes = matchIndexes.split(",");
				int[] matchingIndexes = new int[splittedIndexes.length];
				for (int i = 0; i < splittedIndexes.length; i++) {
					matchingIndexes[i] = Integer.parseInt(splittedIndexes[i]);
				}
				String printMessage = "";
				for (int matchingIndex = 0; matchingIndex < matchingIndexes.length; matchingIndex++) {
					if (addressBookObj.phoneBook[matchingIndexes[matchingIndex]] != null && addressBookObj.matchFound) {
						printMessage += "\nFound:\n";
						printMessage += addressBookObj
								.PrintEntry(addressBookObj.phoneBook[matchingIndexes[matchingIndex]]);
					} else
						break;
				}
				System.out.println(printMessage);
			} else {
				System.out.println("Address Book is not loaded.\n");
			}
			PrintMenu();
			TakeUserChoice(addressBookObj);
			break;
		case "8":
			System.exit(0);
			break;
		}
	}
}
