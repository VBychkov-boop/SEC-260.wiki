### Phase 1: Windows creates the Log File

* Go type "env" into the new Windows 10 VM. Click Into "System Properties" and continue into environment variables.
<img width="337" height="404" alt="image" src="https://github.com/user-attachments/assets/a5f83188-28ef-4397-a590-9401f86f5ef9" />

You'll be opened with a new menu. Click "New" to make a new system variable.

<img width="535" height="130" alt="image" src="https://github.com/user-attachments/assets/5658824d-0843-4201-ae7a-3b5d5aa04479" />

Continue to fill out the system variable information with the following information.

### Phase 2: Test logging

* Kill any and all running HTTPs sites on browser.

* Go to any HTTPS website, and then proceed to log into the logs.

* Open your SSHKEYLOGFILE.log, and you should be greeted with something that looks like this.

<img width="644" height="422" alt="image" src="https://github.com/user-attachments/assets/a45372e7-496f-4602-b09c-4635894008e5" />


If you see this information, proceed with the next phase!



### Troubleshooting
* If you make the file and it does not work, go into the champuser file.

* Continue to make a new .txt file, with the same exact file name. 

* Go back into env variables, and press the file, browse file and basically overwrite it.

* Test it again by going to any HTTPS website. Check the logs in the file and it should be there!
<img width="644" height="422" alt="image" src="https://github.com/user-attachments/assets/4c07d36b-07d8-4662-b03c-1336159d72c7" />


## Phase 3: Install Wireshark

* Continue to install 64 bit wireshark with WinpCap.

**DONT INSTALL USB CAPTURE** 


## Phase 4: 

