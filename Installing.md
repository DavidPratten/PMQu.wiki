*Installing PMQu requires beginner skills in using Visual Basic for Microsoft Office Applications (VBA), and the ability to unzip a Zip archive.*  

PMQu is a Visual Basic for Applications macro that works with MS Project 2010-2013.  Here are the instructions for a first time installation.  
* Download the [latest version](https://github.com/DavidPratten/PMQu/archive/master.zip) of PMQu
* Unzip the downloaded PMQu-master.zip file, and note the folder which now contains PMQu.bas
* Open MS Project
* Click Alt+F11 to open the Microsoft Visual Basic for Applications window.
* Right click on "Modules" under "ProjectGlobal" and then on "Import File" as shown here:  
![Importing PMQu](Resources/importPMQu.png)
* In the "Import File" dialog box, select the PMQu.bas file that was just unzipped and click "Open"
* Set the References for the PMQu macro by:
  * Clicking here, here and here  
![How to Open the References Dialog](Resources/OpenReferences.png)
  * And then ensuring that the "Microsoft Scripting Runtime" is selected.  
![Select Microsoft Scripting Runtime](Resources/References.png)

* If this is your first time installing, then add PMQu to the ribbon to easily run the application. Switch back to the MS Project Application.
  * Click File and Options  
![Choose File Options](Resources/ProjectFileOptions.png)
  * Click here, here and here to edit the Quick Options Toolbar and select Macros from the dropdown.  
![Select Macros](Resources/QuickAccessMacros.png)
  * Click here and here to select and then Add the PMQuQualityCheck macro  
![Add the PMQuQualityCheck macro](Resources/ChooseandAdd.png)
  * The default icon for PMQu can be altered by clicking here and here on the right hand side of the dialog.  
![Change the Icon](Resources/SelectModifyIcon.png)
  * Click any icon and then OK  
![Choose the Icon](Resources/SmileyOK.png)
  * Save the item onto the Quick Options Toolbar  
![Save OK](Resources/AllDoneOK.png)

* Congratulations! Installed! To run PMQu simply click on the Quick Options icon you chose.  
![Run PMQu](Resources/ClicktoRun.png)


