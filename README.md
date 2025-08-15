## VMWare-Install-Kali-Linux-and-Install-Sleuth-Kit

## Register Number : 24001856
## Name : Infant Jesus S
## Date : 15 - 08 - 2025

## AIM:

To install VMware, set up Kali Linux as a virtual machine, and install Sleuth Kit for digital forensic analysis.

## DESIGN STEPS:

## INSTALLING VMware:

Install VMware Workstation Player on your system and download the Kali Linux ISO from its official website.

## INSTALLING VMWARE:

## Step 1 :

## Download VirtualBox :

• Go to: https://www.virtualbox.org/

• Click on the “Downloads” link in the left menu

• Under VirtualBox x.x.x platform packages, click Windows hosts

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bc0f92f4-cfdc-44e9-8635-968d9937e3bc" />

## Step 2 :

## Run the Installer :

• Locate the downloaded .exe file (usually in your Downloads folder)

<img width="1919" height="400" alt="image" src="https://github.com/user-attachments/assets/8ef6c3c8-3a35-40f5-9c67-98572a599f34" />

• Double-click it to run the installer

## Step 3 : 

## Installer Wizard :

• Click Next

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/8d33e191-1616-446d-a61b-e0b573fcec3b" />

• Keep default settings unless you want to change install location or features

• Click Next

## Step 4 : 

## Network Interface Warning :

• Click Yes to proceed (this may temporarily disconnect your internet)

<img width="1917" height="1079" alt="image" src="https://github.com/user-attachments/assets/158a90c6-0747-47bb-bf01-34c043b41cd5" />

## Step 5 : 

## Begin Installation :

• Click Install

• If asked for permission by User Account Control (UAC), click Yes

<img width="1919" height="1078" alt="image" src="https://github.com/user-attachments/assets/caf778d2-2dfb-4c2a-ae43-370a45d37287" />

## Step 6 : 

## Finish Setup :

• Click Finish

• VirtualBox will launch (if the checkbox is ticked)

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b1e4b6f7-4c59-4e31-b09c-66edbcfc5519" />

## INSTALLING KALI LINUX:

## Create a new virtual machine in VMware using the Kali Linux ISO, configure the hardware settings, and complete the installation of Kali Linux.

## Step 1: 

## Open Oracle VirtualBox :

• After installing VirtualBox, open it.

• The main screen of VirtualBox should appear.

## Step 2 : 

## Download Kali Linux VirtualBox Image :

• Go to:

https://cdimage.kali.org/kali-2024.4/kali-linux-2024.4-virtualbox-amd64.7z

• Download the .7z file (Kali Linux VirtualBox image)

<img width="569" height="229" alt="image" src="https://github.com/user-attachments/assets/9de40123-1e48-440c-b334-068746d40a09" />

## Step 3 : 

## Extract the File :

• Use 7-Zip or WinRAR to extract the .7z file:

o Right-click on the downloaded file

o Select "Extract Here" or "Extract to Folder"

• You’ll get a folder containing a .vbox file (VirtualBox Machine Definition File)

## Step 4 : 

## Import Kali Linux into VirtualBox :

• Open VirtualBox

• Click on File → Import Appliance

• Click Choose, then browse to the extracted .vbox file

• Select the .vbox file and click Next

• Keep the default settings as they are

• Click Import Wait for the import process to complete

## Step 5 : 

## Start Kali Linux :

• Once imported, you will see "Kali Linux" in the left panel

• Select it and click Start and the Kali Linux will boot up

<img width="640" height="480" alt="image" src="https://github.com/user-attachments/assets/4b2d4f80-ba6a-46cb-960f-0505ced7a22d" />

<img width="1280" height="800" alt="image" src="https://github.com/user-attachments/assets/0ba82e1a-8ec5-4b79-8699-ed7175d70f35" />

<img width="1920" height="936" alt="image" src="https://github.com/user-attachments/assets/00033179-8c67-4338-a039-8daa9ed4cde7" />

## Step 6 : 

## Use the Terminal in Kali Linux :

• After login (default username: kali, password: kali)

• Open the Terminal (black monitor icon)

• Try the basic Linux commands:

<img width="1920" height="936" alt="image" src="https://github.com/user-attachments/assets/c849968a-6a35-4702-917a-65b66fa4c0cd" />

## INSTALLING SLEUTH KIT :

Open the terminal in Kali Linux and run the command sudo apt install sleuthkit to install Sleuth Kit.

• Download Sleuth Kit from www.sleuthkit.org/sleuthkit/download.php

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/648fed2e-c887-4d15-a28d-a204dff67469" />

● Move the downloaded folder to the program files.

● Go to the system environment variables.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c1034ddd-c9fe-4e2d-a815-39ce120e81ef" />

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/375f4ee9-0a1b-47f1-86e1-55318f6da9ac" />

● Click environment variables.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7d2d0e4e-bf5c-4a2b-883c-38d90da4cab6" />

● Click the path :

● Now add the sleuth kit folder address : 

● And the click ok. USING OF SLEUTH KIT :

<img width="1478" height="747" alt="image" src="https://github.com/user-attachments/assets/baa05b70-9545-4f80-948d-7fdc09d3a55d" />

● Open command prompt and type fls -V to check sleuth kit is installed or not :

● Lists partition layout :

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3ad0ddb5-ea1c-48b3-a0d1-3b8877ece015" />

● Lists files and directories :

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/76138e24-130a-45b1-8b93-db12e97af444" />

These are the some of the commands used in the Sleuth kit 

## OUTPUT:

## RESULT:

The setup and installation of VMware, Kali Linux, and Sleuth Kit was completed successfully.
