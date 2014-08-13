# Main requirements
1. Download as 1 file bundle (zip or something like that)
2. No installation/administrator rights shall be needed
3. All files shall be in 1 directory
4. No other dependencies to any external tool shall be required. The complete application shall be self consistent.
5. In case it's not possible to connect to the storage an error pop-up dialog must be displayed with the reason for failure.

# Download files
1. Files in storage shall be encrypted, names obfuscated.
2. Names of directories in storage shall be obfuscated.
3. The folder view shall present the files/directories with human readable names.
4. It shall be possible to download a file from the storage and save it on a local disk to default directory ("My documents").
5. It shall be possible to download a file to a specified directory on a local disk.
6. It shall be possible to open the default associated application after the file is downloaded to local storage.
7. In case it's not possible to download the file an error pop-up must be displayed with the reason for failure.
8. After start-up the application shall try to connect to the storage with predefined credentials.

# Upload files
1. It shall be possible to select a file on a local disk and upload it to the specified storage location.
2. The file shall be encrypted, the name shall be obfuscated.
3. After the file is uploaded to storage the respective folder shall be refreshed and the new file shall be visible in the tree view and available for download.
4. In case it's not possible to upload a file an error pop-up dialog must be displayed with the reason for failure. 

# Development requirements
1. 0MQ must be used for all time consuming actions.
2. It shall be very easy to switch to another storage.
3. Authentication information shall not be part of this git archive.
4. It shall be very easy to switch the authentication information (application properties? configuration file?)
5. GUI code shall be independent from authentication and from the business logic (like encryption and obfuscation) to be able to switch to another GUI if required.

# Nice to have

## Editor for contacts
1. Create special editor for contacts.
2. All contacts shall be saved in the folder "Contacts" in XML/JSON format.
3. The name of the saved file shall be the name of the contact person.
4. The file shall be encrypted, the name shall be obfuscated.
5. The editor shall provide minimal fields:
   a. Name, Surname
   b. Email
   c. Phone
   d. Address
   e. Notes/Others

## Real delete
1. There shall be a tool to permanently delete a file from a local storage. 
2. The tool shall be part of the total package and require no installation/administrator right to run.