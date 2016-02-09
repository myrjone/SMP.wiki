# Schedule Maker Pro

## Table of Contents

1. [Downloading the project](#download)
2. [Running the application](#running)
3. [Importing data](#importing)
4. [Saving data](#saving)
5. [Opening saved data](#opening)
5. [Setting the constraints](#constraints)
6. [Scheduling](#scheduling)
7. [Exporting the results](#exporting)
8. [Email](#emailing)
9. [Excel Workbooks](#worksheets)
10. [Additional features](#additional)
11. [FAQ](#faq)

## <a name="download"></a>Downloading the project

All distributables can be downloaded from the [releases](https://github.com/myrjone/SMP/releases). Or click the links below for direct download links:

SMP Application: [download](https://github.com/myrjone/SMP/releases/download/v.1.0.0/SMP_1.0.0.zip)  
Excel spreadsheets: [download](https://github.com/myrjone/SMP/releases/download/v.1.0.0/spreadsheets.zip)  
Source code: [download](https://github.com/myrjone/SMP/archive/v.1.0.0.zip)

If building from the source code, Ant 1.9.3 and JDK 1.8.066 were used to build the project. Previous versions may work, but are not recommended.

## <a name="running"></a>Running the application

To run, simply double-click the SMP.jar file from within the extracted dist folder (note that the dist folder can be renamed to something more meaningful). It is not advised to move the SMP.jar file, or rename any of the other subdirectories as this could cause unexpected behavior.

Once you have launched SMP.jar, wait until the application home page opens (this can take upwards of ten seconds, so be patient). If successful, you should see:

![Initial View](https://github.com/myrjone/SMP/wiki/images/initial_open.png)

## <a name="Importing"></a>Importing data

#### Import new data

To import new data into the application, click the Import button on the top toolbar.

![Import button](https://github.com/myrjone/SMP/wiki/images/import_button.png)

This will open a file dialog box asking for the course list file (in .csv format). Navigate to the course file. *This should be a single .csv file*. Once selected, you will be prompted to open the *directory* containing all of ta files. This directory should contain properly formatted .csv files. Select the directory (double-click it in the prompt and select Open).

You will now be prompted to enter the schedule title. This is the name that will appear at the top of any exported .pdf files as well as the top of the application. Enter the title and select Okay. You should now see the fully populated schedule:

![Pre-scheduling](https://github.com/myrjone/SMP/wiki/images/pre_scheduling.png)

## <a name="saving"></a>Saving a schedule

You can save a schedule at any point by clicking the Save As... button on the top toolbar.

![Save button](https://github.com/myrjone/SMP/wiki/images/saving_initial.png)

You can save it wherever you like. If, however, you save it in either the [application root directory]/data/tarostering/solved or [application root directory]/data/tarostering/unsolved directories, it will appear in the corresonding quick-open pane on the left for easier access.

![Unsolved](https://github.com/myrjone/SMP/wiki/images/quick-open-unsolved.png)

When opening this in the future, it will restore the project to exactly the state as when you saved it.

## <a name="opening"></a>Opening a schedule

You can open a schedule by clicking the Open button on the top toolbar.

![Opening](https://github.com/myrjone/SMP/wiki/images/opening.png)

Simply navigate to the file and click open.

## <a name="constraints"></a>Setting the constraints

You can modify the number of courses assigned to TAs by clicking the Edit Constraints button on the bottom toolbar. 

![Constraint](https://github.com/myrjone/SMP/wiki/images/constraint.png)

Note that this must be done *before* scheduling occurs. Simply enter the desired numbers and click the submit button.

## <a name="scheduling"></a>Scheduling

Once you are ready to create a schedule, click the solve button in the top right corner of the application.

![Solve button](https://github.com/myrjone/SMP/wiki/images/solveButton.png)

You will see a solving animation bar appear on the top toolbar signifying that the application is currently in a solving state. You will also notice that Unassigned courses numbers disappear from the header and appear next to their assigned TAs in the application content pane. While solving, these courses may move around as the application attempts to generate the best possible schedule.

To turn off screen animations, check the 'Refresh screen during solving box' in the bottom-right corner.

![No Animation](https://github.com/myrjone/SMP/wiki/images/noAnimation.png)

You can monitor the progress by looking at the score panel located along the bottom of the application window. It contains a Latest best score followed by a [number]hard, and a [number]soft. The hard number corresponds with the hard constraint score and the soft corresponds with the soft score. A score of 0 signifies a best match possible in both categories. Thus, a 0hard/0soft would be a perfect score - all constraints have been successfully satisified. The more negative a number is, the less satisfactory the outcome (meaning constraints have been violated).

![Score panel](https://github.com/myrjone/SMP/wiki/images/scorePanel.png)

When you have reached a satisfactory score, you may hit the Terminate solving early button in the top right of the application screen (was formerly the Solve button before solving). On a small enough dataset, the application may terminate on its own, but for large datasets you will have to terminate solving yourself. This will halt the solving process, and all assigned courses will be located next to their assigned TAs.

![Terminate Solving](https://github.com/myrjone/SMP/wiki/images/terminateSolving.png)

If you are unhappy with an assigned section, you may click on the CRN of the course in question to open a dialog box with a drop-down of all TA names. Simply select the TA you wish this course to go to and it will be reassigned. Note that if you re-solve this dataset, this selection will be ignored and the course will be re-assigned (or assigned to a new TA).

![Change TA](https://github.com/myrjone/SMP/wiki/images/changeTa0.png)

![Change TA](https://github.com/myrjone/SMP/wiki/images/changeTa.png)

Once solving has commenced, you can click the Constraint matches button in the bottom right of the application screen to view any constraint violations. The important information on this screen is the Constraint name (telling you which constraint was violated), the Score level (which is the weight subtracted from the score when it is violated), the Match count, which tells you how many violates occured, and the Weight total, which is simply the product of the Score level and the Match count.

![Constraint Matches](https://github.com/myrjone/SMP/wiki/images/constraintViolations0.png)

## <a name="exporting"></a>Exporting the results

Once the schedule has been solved, click the Export as... button on the top toolbar. You will be prompted with a file dialog. Enter the desired filename (the Schedule title is the default), select the location you would like the file to be saved to (defaults to the Solved directory within the data folder), and select the appropriate filetype (pdf is the default).

![Export](https://github.com/myrjone/SMP/wiki/images/export.png)

## <a name="email"></a>Email

####Email All

To email each TA in the current dataset, click the Email All button along the top toolbar. You will be prompted for your e-id and password (note that the application does not save the password). You will then see an email prompt with a customizable subject and body. When you are finished, click the send button and the application will email each TA with a pdf of the courses they are currently assigned to (note that a TA will receive a pdf even if they have not been assigned any courses).

![Email All](https://github.com/myrjone/SMP/wiki/images/emailall.png)

####Email Individual

To email an individual TA, scroll to their name in the main application content panel. Click on the button with the envelope icon located to the bottom right of their name (might be down a ways depending on how big the panel is. You will be prompted for your e-id and password. Once entered, an email popup form will appear. Enter the desired information and click the send button.

![Email One](https://github.com/myrjone/SMP/wiki/images/emailindividual.png)

![Email One](https://github.com/myrjone/SMP/wiki/images/emailindividual2.png)

![Email One](https://github.com/myrjone/SMP/wiki/images/emailindividual1.png)

## <a name="worksheets"></a>Excel workbooks

Navigate to the SMP homepage and click the code section. Above the source files you should see a navigation bar with a 'releases' label. Click on this and you will be taken to the [releases](https://github.com/myrjone/SMP/releases) page. Under Downloads, click the spreadsheets.zip file to download the .zip file. Unzip to create the spreadsheets directory containing both spreadsheets.

####taSpreadsheet.xlsx

This is the spreadsheet intended to be sent to the TAs themselves. The TA will enter their information and will send it back (as an xlsx file). All TA-received xlsx files will need to be contained within their own directory.

The TA will need to enter their first name, last name, and eid (marked by a green cell in the worksheet). They will then mark the times they are available by selecting the appropriate value for *each* day/time. The TA will then save this and return to the sender.

In the event that different time ranges need to be used, change the Time headers as needed, following the format that is already in place. For example, to use one hour increments, Cell B12 would read 0800 - 0900, and Cell C12 would read (8am - 9am). If additional columns are created, then copy the cells containing the drop-downs to the new column. **ONLY CHANGE THE TIME RANGES AND ADD/REMOVE DROP-DOWN COLUMNS**. Changing the location of other cells/labels will likely prevent the taSpreadSheetMacro.xlsm from working properly.

####taSpreadsheetMacro.xlsm

Once all of the taSpreadsheet.xlsx files have been received and placed in their own directory (note that they can be renamed), you are free to open taSpreadsheetMacro.xlsm. A form should popup automatically - if it does not, you may need to mark the file as secure, close, and re-open it. Once running, click on the first button, which prompts for the location of the directory containing all of the taSpreadsheet.xlsx files. Then, click the second button to specify the output directory - it is highly recommended that you use the dist/data/tarostering/import/taFiles directory available after unzipping SMP.zip. Once both locations have been specified, click the convert button. You will be notified of how many files were successfully converted. The output folder specified will now contain the convert .csv files (the specified eid will be the filename).

## <a name="additional"></a>Additional features

## <a name="faq"></a>FAQ
