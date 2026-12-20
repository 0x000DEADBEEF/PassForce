PassForce

A Windows desktop application with a modern dark interface and blue accents.

About

PassForce is a Python-based desktop application featuring password list generation, customizable settings and TXT file management.

Features
Modern dark user interface
Password list generator
Customizable password length and quantity
Lowercase and uppercase letters
Numbers and special characters
Import custom TXT files
Export generated lists
Progress bar and statistics
Adjustable speed and countdown
Custom application icon
Download

Download the latest version here:

Download PassForce – Latest Release

Installation
Download PassForce.zip from Releases.
Extract the ZIP file.
Open the extracted PassForce folder.
Double-click PassForce.exe.

Important: Do not delete or move the _internal folder. It contains files required by the application.

No separate Python installation is required.

System Requirements
Windows 10 or Windows 11
64-bit operating system
PowerShell Download

You can also download PassForce using PowerShell:

powershell
$Url = "https://github.com/0x000DEADBEEF/PassForce/releases/latest/download/PassForce.zip"

$Zip = "$env:USERPROFILE\Downloads\PassForce.zip"
$Folder = "$env:USERPROFILE\Downloads\PassForce"

Invoke-WebRequest -Uri $Url -OutFile $Zip

Expand-Archive -Path $Zip -DestinationPath $Folder -Force

Start-Process "$Folder\PassForce\PassForce.exe"

Disclaimer

PassForce is intended for educational purposes and authorized testing only.

Only use the application on systems and accounts for which you have explicit permission.

Version

Current version: 1.0
