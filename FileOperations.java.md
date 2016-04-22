
// Name: ASHWINI KUMAR BUSI

// Course Name: ADVANCED PROGRAMMING CONCEPTS

// Course : MCIS 5103 Section: 33

// Stu ID: 9999 91446

// This program Demonstrates File Operations of the project.

package Project_Ashwin; // Declaration of Package

import java.io.BufferedReader;
import java.io.File;
import java.io.FileReader;
import java.io.FileWriter;
import java.io.IOException;
import java.io.InputStreamReader; // Declaration of Libraries 
import java.util.Calendar;
import java.util.Date;
import java.text.DateFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;

public class FileOperations {
	static String fileExtension = "phnbk";
	static File folder = new File(".");
	static String fileName = "";
	static String password = "";

	static AddressBook ReadFile(AddressBook addressBookObj) throws IOException, ParseException {
		File[] listOfAllFiles = folder.listFiles();
		// 100 here is arbitrary, as there can be any number of address books in
		// the folder
		String[] addressBooks = new String[100];
		int index = 0;
		for (int i = 0; i < listOfAllFiles.length; i++) {
			if (listOfAllFiles[i].getName().endsWith(fileExtension)) {
				addressBooks[index] = listOfAllFiles[i].getName();
				index++;
			}
		}
		if (index == 0) {
			System.out.println("Error. No address book found\n");
		} else {
			addressBookObj = new AddressBook();
			System.out.println("Found the following address books:");
			for (int i = 0; i < index; i++) {
				System.out.println((i + 1) + ". " + addressBooks[i]);
			}
			System.out.print("Please enter serial number of file: ");
			BufferedReader consoleReader = new BufferedReader(new InputStreamReader(System.in));
			String fileNumber = consoleReader.readLine();
			fileName = addressBooks[Integer.parseInt(fileNumber) - 1];
			BufferedReader reader = new BufferedReader(new FileReader(fileName));
			System.out.print("Enter password to open address book: ");
			password = consoleReader.readLine();
			String unencryptedContent = "";
			int j = 0;
			int readChar;
			while ((readChar = reader.read()) != -1) {
				int result = readChar ^ password.charAt(j);
				unencryptedContent += (char) result;
				j++;
				if (password.length() == j + 1)
					j = 0;
			}
			String[] splittedContent = unencryptedContent.split("\n");
			DateFormat dateFormat = new SimpleDateFormat("EEE MMM dd hh:mm:ss Z yyyy");
			int lineNum = 0;
			for (int i = 0; i < splittedContent.length; i++) {
				String line = splittedContent[i];
				String[] phonebookEntry = line.split(",");
				PhoneBookEntry entry = new PhoneBookEntry();
				entry.firstName = phonebookEntry[0];
				entry.lastName = phonebookEntry[1];
				entry.phoneNumber = phonebookEntry[2];
				// To convert string to date
				entry.dateOfBirth = dateFormat.parse(phonebookEntry[3]);
				entry.address = phonebookEntry[4];
				entry.emailAddress = phonebookEntry[5];
				addressBookObj.phoneBook[lineNum] = entry;
				lineNum++;
				addressBookObj.count++;
			}
			reader.close();
		}
		System.out.println("Loaded file: " + fileName);
		PhoneBookEntry[] bdaysToday = new PhoneBookEntry[addressBookObj.phoneBook.length];
		PhoneBookEntry[] bdaysTomorrow = new PhoneBookEntry[addressBookObj.phoneBook.length];
		PhoneBookEntry[] bdaysDayAfterTomorrow = new PhoneBookEntry[addressBookObj.phoneBook.length];
		int bdayCount = 0;
		System.out.println("-----Birthdays-----");
		Date today = new Date();
		for (int i = 0; i < addressBookObj.phoneBook.length; i++) {
			if (addressBookObj.phoneBook[i] != null) {
				Calendar dob = Calendar.getInstance();
				dob.setTime(addressBookObj.phoneBook[i].dateOfBirth);
				Calendar thisDay = Calendar.getInstance();
				thisDay.setTime(today);
				int dobMonth = dob.get(Calendar.MONTH);
				int dobDay = dob.get(Calendar.DAY_OF_MONTH);
				int dobYear = dob.get(Calendar.YEAR);
				int todayMonth = thisDay.get(Calendar.MONTH);
				int todayDay = thisDay.get(Calendar.DAY_OF_MONTH);
				int todayYear = thisDay.get(Calendar.YEAR);
				if(dobMonth == todayMonth) {
					int differenceInDays = dobDay - todayDay;
					if (Math.abs(differenceInDays) == 0) {
						bdaysToday[bdayCount] = addressBookObj.phoneBook[i];
						bdayCount++;
					} else if (Math.abs(differenceInDays) == 1) {
						bdaysTomorrow[bdayCount] = addressBookObj.phoneBook[i];
						bdayCount++;
					} else if (Math.abs(differenceInDays) == 2) {
						bdaysDayAfterTomorrow[bdayCount] = addressBookObj.phoneBook[i];
						bdayCount++;
					}
				}				
			}
		}
		if (bdayCount == 0) {
			System.out.println("No birthdays in recent time");
		} else {
			System.out.println("----Today----");
			for (int i = 0; i < bdaysToday.length; i++) {
				if (bdaysToday[i] != null) {
					System.out.println((i + 1) + "." + bdaysToday[i].firstName);
				}
			}
			System.out.println("----Tomorrow----");
			for (int i = 0; i < bdaysTomorrow.length; i++) {
				if (bdaysTomorrow[i] != null) {
					System.out.println((i + 1) + "." + bdaysTomorrow[i].firstName);
				}
			}
			System.out.println("----Day After Tomorrow----");
			for (int i = 0; i < bdaysDayAfterTomorrow.length; i++) {
				if (bdaysDayAfterTomorrow[i] != null) {
					System.out.println((i + 1) + "." + bdaysDayAfterTomorrow[i].firstName);
				}
			}
		}
		return addressBookObj;
	}

	static void WriteFile(AddressBook addressBookObj) throws IOException {
		System.out.print("Enter password to secure the address book: ");
		BufferedReader reader = new BufferedReader(new InputStreamReader(System.in));
		password = reader.readLine();
		FileWriter writer = null;
		if (fileName == "") {
			System.out.print("Please enter the name of the file: ");
			fileName = reader.readLine();
			File addressBookFile = new File(fileName + "." + fileExtension);
			// creates the file
			addressBookFile.createNewFile();
			fileName = fileName + "." + fileExtension;
			writer = new FileWriter(fileName);
		} else {
			if (fileName.contains(".")) {
				writer = new FileWriter(fileName);
			}
		}
		String content = "";
		for (int i = 0; i < addressBookObj.count; i++) {
			if (addressBookObj.phoneBook[i] != null) {
				content += addressBookObj.phoneBook[i].firstName + "," + addressBookObj.phoneBook[i].lastName + ","
						+ addressBookObj.phoneBook[i].phoneNumber + "," + addressBookObj.phoneBook[i].dateOfBirth + ","
						+ addressBookObj.phoneBook[i].address + "," + addressBookObj.phoneBook[i].emailAddress + "\n";
			}
		}
		String encryptedContent = "";
		int j = 0;
		for (int i = 0; i < content.length(); i++) {
			int result = content.charAt(i) ^ password.charAt(j);
			encryptedContent += (char) result;
			j++;
			if (password.length() == j + 1)
				j = 0;
		}
		writer.write("");
		writer.append(encryptedContent);
		writer.close();
		System.out.println("Phone book saved to " + fileName);
	}

}
