
// Name: ASHWINI KUMAR BUSI

// Course Name: ADVANCED PROGRAMMING CONCEPTS

// Course : MCIS 5103 Section: 33

// Stu ID: 9999 91446

// This program Demonstrates AddressBook of the project.

package Project_Ashwin; // Declaration of Package

import java.util.Date;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
// Declaration of Libraries 
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.util.Arrays;

public class AddressBook {
	int addressBookLimit = 1000;
	PhoneBookEntry[] phoneBook = new PhoneBookEntry[addressBookLimit]; // Array
																		// Declaration
	BufferedReader consoleReader = new BufferedReader(new InputStreamReader(System.in));
	int count = 0;
	DateFormat dateFormat = new SimpleDateFormat("MM/dd/yyyy");
	Boolean matchFound = false;

	void AddEntry() throws ParseException, IOException {
		// count = phoneBook.Length;
		if (count <= addressBookLimit) {
			PhoneBookEntry newEntry = new PhoneBookEntry();
			System.out.print("Enter First Name: ");
			newEntry.firstName = consoleReader.readLine();
			System.out.print("Enter Last Name: ");
			newEntry.lastName = consoleReader.readLine();
			System.out.print("Enter Phone Number: ");
			newEntry.phoneNumber = consoleReader.readLine();
			System.out.print("Enter Date Of Birth (mm/dd/yyyy): ");
			// To convert string to date
			newEntry.dateOfBirth = dateFormat.parse(consoleReader.readLine());
			System.out.print("Enter Address: ");
			newEntry.address = consoleReader.readLine();
			System.out.print("Enter Email Address: ");
			newEntry.emailAddress = consoleReader.readLine();
			phoneBook[count] = newEntry;
			System.out.println("Added entry successfully");
			count++;
		} else {
			System.out.println("Failed to add entry. Address Book full!");
		}
	}

	void RemoveEntry() throws IOException {
		if (count <= 0) {
			System.out.println("Cannot remove any entry! Address book empty!");
		} else {
			System.out.print("Enter the last name of the contact you want to remove: ");
			String entryLastName = consoleReader.readLine();
			Boolean isEntryRemoved = false;
			String matchIndexes = SearchEntry(entryLastName);
			String[] splittedIndexes = matchIndexes.split(",");
			int[] entryIndexes = new int[splittedIndexes.length];
			for (int i = 0; i < splittedIndexes.length; i++) {
				entryIndexes[i] = Integer.parseInt(splittedIndexes[i]);
			}
			for (int i = 0; i < entryIndexes.length; i++) {
				phoneBook[entryIndexes[i]] = null;
				ReshuffleAddressBook(entryIndexes[i]);
			}
			isEntryRemoved = true;
			count--;
			if (!isEntryRemoved) {
				System.out.println("No entry found with the given last name");
			} else {
				System.out.println("Removed matching entries");
			}
		}
	}

	void ReshuffleAddressBook(int emptyIndex) {
		for (int i = emptyIndex; i < count; i++) {
			phoneBook[i] = phoneBook[i + 1];
		}
	}

	void EditEntry() throws ParseException, IOException {
		System.out.print("Enter the last name of the contact you want to edit: ");
		String entryLastName = consoleReader.readLine();
		// This flag is used to let user to modify multiple fields of phone
		// entry.
		Boolean modifyAgainFlag = false;
		String matchIndexes = SearchEntry(entryLastName);
		String[] splittedIndexes = matchIndexes.split(",");
		int[] entryIndexes = new int[splittedIndexes.length];
		for (int i = 0; i < splittedIndexes.length; i++) {
			entryIndexes[i] = Integer.parseInt(splittedIndexes[i]);
		}
		for (int i = 0; i < entryIndexes.length; i++) {
			do {
				System.out.println(
						"Which field do you want to modify?\n1. First Name\n2. Last Name\n3. Phone Number\n4. Date of Birth\n5. Address\n6. Email Address");
				System.out.print("Enter the field number: ");
				switch (Integer.parseInt(consoleReader.readLine())) {
				case 1:
					System.out.print("Enter the first name: ");
					phoneBook[entryIndexes[i]].firstName = consoleReader.readLine();
					break;
				case 2:
					System.out.print("Enter the last name: ");
					phoneBook[entryIndexes[i]].lastName = consoleReader.readLine();
					break;
				case 3:
					System.out.print("Enter the phone number: ");
					phoneBook[entryIndexes[i]].phoneNumber = consoleReader.readLine();
					break;
				case 4:
					System.out.print("Enter Date Of Birth (mm/dd/yyyy): ");
					// To convert string to date
					phoneBook[entryIndexes[i]].dateOfBirth = dateFormat.parse(consoleReader.readLine());
					break;
				case 5:
					System.out.print("Enter the address: ");
					phoneBook[entryIndexes[i]].address = consoleReader.readLine();
					break;
				case 6:
					System.out.print("Enter the email address: ");
					phoneBook[entryIndexes[i]].emailAddress = consoleReader.readLine();
					break;
				default:
					System.out.println("Invalid number received. Please enter a number between 1 to 6");
				}
				System.out.print("Do you want to modify another field?\nType 'yes' or 'no': ");
				if ("yes" == consoleReader.readLine()) {
					modifyAgainFlag = true;
				}
			} while (modifyAgainFlag);
			if (!modifyAgainFlag)
				break;
		}
	}

	String[] SortPhoneBookEntries(String[] fieldEntries) {
		String[] entries;
		entries = fieldEntries;
		Arrays.sort(entries);
		return entries;
	}

	void SortAddressBook() throws NumberFormatException, IOException {
		System.out.println(
				"Using which field do you want to sort?\n1. First Name\n2. Last Name\n3. Phone Number\n4. Date of Birth\n5. Address\n6. Email Address");
		System.out.print("Enter the field number: ");
		PhoneBookEntry[] sortedPhoneBook = new PhoneBookEntry[addressBookLimit];
		switch (Integer.parseInt(consoleReader.readLine())) {
		case 1:
			String[] firstNames = new String[count];
			for (int i = 0; i < phoneBook.length; i++) {
				if (phoneBook[i] != null)
					firstNames[i] = phoneBook[i].firstName.toLowerCase();
				else
					break;
			}
			firstNames = SortPhoneBookEntries(firstNames);
			for (int i = 0; i < firstNames.length; i++) {
				for (int j = 0; j < phoneBook.length; j++) {
					if (phoneBook[j] != null) {
						if (phoneBook[j].firstName.toLowerCase().equalsIgnoreCase(firstNames[i])) {
							sortedPhoneBook[i] = phoneBook[j];
						}
					} else
						break;
				}
			}
			break;
		case 2:
			String[] lastNames = new String[count];
			for (int i = 0; i < phoneBook.length; i++) {
				if (phoneBook[i] != null)
					lastNames[i] = phoneBook[i].lastName.toLowerCase();
				else
					break;
			}
			lastNames = SortPhoneBookEntries(lastNames);
			for (int i = 0; i < lastNames.length; i++) {
				for (int j = 0; j < phoneBook.length; j++) {
					if (phoneBook[j] != null) {
						if (phoneBook[j].lastName.toLowerCase().equalsIgnoreCase(lastNames[i])) {
							sortedPhoneBook[i] = phoneBook[j];
						}
					} else
						break;
				}
			}
			break;
		case 3:
			String[] phoneNumbers = new String[count];
			for (int i = 0; i < phoneBook.length; i++) {
				if (phoneBook[i] != null)
					phoneNumbers[i] = phoneBook[i].phoneNumber.toLowerCase();
				else
					break;
			}
			phoneNumbers = SortPhoneBookEntries(phoneNumbers);
			for (int i = 0; i < phoneNumbers.length; i++) {
				for (int j = 0; j < phoneBook.length; j++) {
					if (phoneBook[j] != null) {
						if (phoneBook[j].phoneNumber.toLowerCase().equalsIgnoreCase(phoneNumbers[i])) {
							sortedPhoneBook[i] = phoneBook[j];
						}
					} else
						break;
				}
			}
			break;
		case 4:
			System.out.println("Sort by date is not implemented. Please sort using other fields");
			break;
		case 5:
			String[] addresses = new String[count];
			for (int i = 0; i < phoneBook.length; i++) {
				if (phoneBook[i] != null)
					addresses[i] = phoneBook[i].address.toLowerCase();
				else
					break;
			}
			addresses = SortPhoneBookEntries(addresses);
			for (int i = 0; i < addresses.length; i++) {
				for (int j = 0; j < phoneBook.length; j++) {
					if (phoneBook[j] != null) {
						if (phoneBook[j].address.toLowerCase().equalsIgnoreCase(addresses[i])) {
							sortedPhoneBook[i] = phoneBook[j];
						}
					} else
						break;
				}
			}
			break;
		case 6:
			String[] emailAddresses = new String[count];
			for (int i = 0; i < phoneBook.length; i++) {
				if (phoneBook[i] != null)
					emailAddresses[i] = phoneBook[i].emailAddress.toLowerCase();
				else
					break;
			}
			emailAddresses = SortPhoneBookEntries(emailAddresses);
			for (int i = 0; i < emailAddresses.length; i++) {
				for (int j = 0; j < phoneBook.length; j++) {
					if (phoneBook[j] != null) {
						if (phoneBook[j].emailAddress.toLowerCase().equalsIgnoreCase(emailAddresses[i])) {
							sortedPhoneBook[i] = phoneBook[j];
						}
					} else
						break;
				}
			}
			break;
		default:
			System.out.println("Invalid number received. Please enter a number between 1 to 6");
		}
		phoneBook = sortedPhoneBook;
	}

	String PrintEntry(PhoneBookEntry entry) {
		return "First Name: " + entry.firstName + "\nLast Name: " + entry.lastName + "\nPhone Number: "
				+ entry.phoneNumber + "\nDate of Birth: " + entry.dateOfBirth + "\nAddress: " + entry.address
				+ "\nEmail Address: " + entry.emailAddress;
	}

	String SearchEntry(String lastName) {
		String matchingIndexes = "";
		for (int i = 0; i < phoneBook.length; i++) {
			if (phoneBook[i] != null) {
				if (phoneBook[i].lastName.startsWith(lastName)) {
					matchingIndexes += i + ",";
					matchFound = true;
				}
			} else {
				// matchFound = false;
				break;
			}
		}
		if (matchFound == false) {
			System.out.println("No entry found with the given last name");
		}
		if (matchingIndexes.endsWith(",")) {
			matchingIndexes = matchingIndexes.substring(0, matchingIndexes.length() - 1);
		}
		return matchingIndexes;
	}

}
