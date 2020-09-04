## Contents
[First View](https://github.com/SiLeBAT/epi-lab-resources/wiki/MiBi-Portal-Mockup#first-view-mpv_a)<br>
[View after upload of a file (without login)](https://github.com/SiLeBAT/epi-lab-resources/wiki/MiBi-Portal-Mockup#view-after-upload-of-a-file-without-login-mpv_b)<br>
[View after login showing all options for registered users](#view-after-login-showing-all-options-for-registered-users-mpv_c)<br>

## First View (MPV_A)

This is what the user sees when the Mibi-Portal link is opened in a browser.

![MPV_A](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_A.png)

The user only sees a login button and a huge central button.<br>
* MPV_A_01: Login button<br>
* MPV_A_02: Upload button. This button can be clicked, after which a file browser opens and only a Probeneinsendebogen can be selected (meaning XLS or XLSX with first sheet name "Einsendeformular"). Another option is to drag and drop a Probeneinsendebogen onto this button. Both options trigger the validation routine; see 
[#14](https://github.com/SiLeBAT/epi-lab-client/issues/14), 
[#16](https://github.com/SiLeBAT/epi-lab-client/issues/16). Data can also be edited (see
[#17](https://github.com/SiLeBAT/epi-lab-client/issues/18), 
[#18](https://github.com/SiLeBAT/epi-lab-client/issues/17),
[#19](https://github.com/SiLeBAT/epi-lab-client/issues/19).<br>
Entries can be corrected online and the validation routine will start anew - either 


## View after upload of a file (without login) (MPV_B)
![MPV_B](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_B.png)<br>
* MPV_B_01: Small notice, highlighted; appears, if the user is NOT logged in and uploads a Probeneinsendebogen. If the user clicks the button 'Login', the portal should display the validation result again after the login procedure. The user must be able to save this validation result and to send data directly to BfR (without having to upload the same Probeneinsendebogen again).<br>

[Back to top](#contents)<br><br>


## View after login showing all options for registered users (MPV_C)
![MPV_C](https://github.com/SiLeBAT/epi-lab-resources/blob/master/Mibi-Portal_C6.png)<br>
* MPV_C_01: Mibi-Portal; no function, just for the user to know what this Website is called;<br>
* MPV_C_02: Upload a Probeneinsendebogen; click on button opens a file browser in which only XLS and XLSX can be selected; see 
[#14](https://github.com/SiLeBAT/epi-lab-client/issues/14), 
[#16](https://github.com/SiLeBAT/epi-lab-client/issues/16).<br>
* MPV_C_03: Enter data by hand; click on button opens a new table with file headline (see MPV_C_21), the Probeneinsendebogen column headlines and one empty data row; ; see 
[#17](https://github.com/SiLeBAT/epi-lab-client/issues/17), 
[#18](https://github.com/SiLeBAT/epi-lab-client/issues/18),
[#19](https://github.com/SiLeBAT/epi-lab-client/issues/19),
[#25](https://github.com/SiLeBAT/epi-lab-client/issues/25),
[#26](https://github.com/SiLeBAT/epi-lab-client/issues/26),
[#27](https://github.com/SiLeBAT/epi-lab-client/issues/27).<br>
* MPV_C_04: Validate data; for data edited online the user can set in the user profile whether data will be
1. validated immediately after a cell was changed or<br>
2. validated only if this button is clicked.<br>
* MPV_C_05: Edit data; if the user has uploaded and saved data sets which have not been sent to BfR, this button shows all these data rows. The button always shows the number of data rows not sent to BfR (here: 12 rows). If this button is clicked, these 12 rows will be shown and errors, warnings and autocorrections will be highlighted in red, yellow and blue, respectively.<br>
* MPV_C_06: Send data; clicking the large button starts one of the options preselected by the user:<br>
1. Send data to BfR by email<br>
2. Send data to BfR by email and open file browser to save data as Probeneinsendebogen (for each NRL one file)<br>
3. Send data to BfR by email and open print menu to print the Probeneinsendebogen (for each NRL one file)<br>
4. Send data to BfR by email, open file browser to save data as Probeneinsendebogen and, finally, open print menu<br>
The user can set the preferred option in the user profile or select the option directly by clicking the narrow button with the arrow, situated on the right of "Daten senden"; see
[#20](https://github.com/SiLeBAT/epi-lab-client/issues/20),
[#21](https://github.com/SiLeBAT/epi-lab-client/issues/21),
[#22](https://github.com/SiLeBAT/epi-lab-client/issues/22).<br>
* MPV_C_07: Print Probeneinsendebogen; opens print menu to print the Probeneinsendebogen (for each NRL one file). Data rows from all open 'files' will be sorted by NRL and printed (here: 2 files = MPV_C_19 and MPV_C_23).<br>
* MPV_C_08: Save data; if the user wants to keep uploaded data but not yet send them to BfR, data can be stored online. Data rows which were not sent will be shown if button "Daten bearbeiten" is clicked (see MPV_C_05) and all data rows can be seen if button "Meine Daten" is clicked (see MPV_C_10).<br>
* MPV_C_09: The last button which has been aktivated has a white background and a blue font (in contrast to all the other buttons in the first row with a blue background and a white font).<br>
* MPV_C_10: My data; shows all data rows the user has uploaded; the total number is always shown in the button in the orange circle next to the harddisk symbol (here: 13 data rows); in the user profile the user can set visualisation options:<br>
1. Show all data<br>
2. Show data from this year (this is relevant because every Zoonosen-Stichprobenplan is valid from 1.1. to 31.12.)<br>
3. Show data from last month<br>
4. Show data uploaded/created between [date] and [date]<br>
5. Show last [Number] uploads (e.g. last 10 uploads; if there were nine uploads with two data rows and one upload containing 30 data rows, then 48 data rows will be shown)<br>
6. Show last [Number] data rows (e.g. 20 rows);<br>
see [#29](https://github.com/SiLeBAT/epi-lab-client/issues/29),
[#34](https://github.com/SiLeBAT/epi-lab-client/issues/34),
[#36](https://github.com/SiLeBAT/epi-lab-client/issues/36).<br>
* MPV_C_11: Report problem; in the dropdown box or in the user profile the user can choose (see also MPV_C_06):<br>
1. Send email to BfR<br>
2. Send email to BfR and attach screenshot from current view (similar to ALT+Print)<br>
3. Send email to BfR and attach screenshot of highlighted data row; after clicking the button, the user is requested to click on a data row (e.g. click on row header)<br>
* MPV_C_12: User profile; show user profile. Contains Name, affiliation, edit password; contains menus for button standard choices (see MPV_C_06, MPV_C_10, MPV_C_11)<br>
* MPV_C_13: Logout; after logout it should NOT be possible to reach data again by clicking the browser button 'one page back'.<br>
* MPV_C_14: File filter; in this row it is possible to search for database ID, date, type and/or filename. It is also possible to sort by these items. Clicking on "Nur Dateien anzeigen" or "Alle Daten anzeigen" (MPV_C_16) clears the filters and resets the sorting option to standard: Sort by ID (descending) and by data row header (ascending).<br>
* MPV_C_15: Filter text entry and sorting button (grey triangle); when typing text in the white box autotext is offered and a dropdown field showing several examples from the database matching the entered text. For dates a clickable calendar would be great showing one month and all days highlighted on which files were uploaded.<br>
All shown data files (whether the filter is used or not) can be sorted by clicking on one of the grey triangles next to the white search box (e.g. filter for type = "Hochgeladene Datei" and sort by filename). The standard sorting of files is by ID (descending) which is - as the latest upload gets the highest ID - the same as sorting by date.<br>
* MPV_C_16: Show files only or all data rows; clicking on "Nur Dateien anzeigen" results (in this screenshot) in two grey lines (MPV_C_19 and MPV_C_23), showing only ID, date, type and filename. clicking on "Alle Daten anzeigen" results in the current view on the screenshot - filenames and data rows. That the latter option was chosen can be seen because the button has a white background and a blue font.<br>
* MPV_C_17: Data row filter; in this row it is possible to search for entries in the columns of the Probeneinsendebogen. Clicking on "Nur Dateien anzeigen" or "Alle Daten anzeigen" (MPV_C_16) clears the filters and resets the sorting option to standard: Sort by data row header (ascending). This can also be combined with the file filter: Filter for files with type = "Online eingegebener Datensatz", filter in the remaining data rows for "Erreger" = "Escheri" and sort data rows by matrix.<br>
* MPV_C_18: Filter text entry and sorting button (grey triangle); for every column it is possible to filter and sort data rows, analogous to the file filter (see MPV_C_15).<br>
* MPV_C_19: Information on a file. A file in this context means the content of an uploaded Probeneinsendebogen or a data set entered online. Structure:<br>
1. for uploaded XLSX: [database ID] [Date of upload] "Hochgeladene Datei:" [file name including type]<br>
2. for data typed in online: [database ID] [Date of upload] ["Online eingegebener Datensatz:"][Laboratory of user]"_"[date and time including seconds]<br>
The gap between each element can vary and needs to adjusted so that the elements are always below the according filters (see MPV_C_14).<br>
* MPV_C_20: Show/hide data rows button; with this blue triangle button it is possible to adjust the view a little further to the user's needs. If the option "Nur Dateien anzeigen" (MPV_C_16) is activated, the user could show data rows for a specific file while all the other data rows remain hidden. And the other way around: If "Alle Daten anzeigen" is selected the user can hide data rows of a specific file by clicking the blue triangle. It is possible to show/hide data rows of several file views manually.<br>
* MPV_C_21: Edit/enter data online and show autotext in dropdown list; clicking into a cell the user can enter text. In case of ADV codes and ADV text autotext is offered as soon as the user starts typing. In this example, the user entered "Plan" and immediately gets a dropdown list containing the first 10 hits with "Plan" from ADV catalogue no. four. One of the entries can be selected, either by keyboard (arrow down / page down followed by enter) or with a left mouse click.<br>
* MPV_C_22: Scroll bar for dropdown list; it might happen that there are many more than 10 entries and the scroll bar can be used for jumping to the desired entry faster than by turning the mouse wheel.<br>
* MPV_C_23: Example of a filename from data which was entered online.<br><br>
[Back to top](#contents)<br>