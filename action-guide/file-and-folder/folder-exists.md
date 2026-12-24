---
description: Check whether a folder exists on your computer.
---

# Folder exists

Folder exists is an action used to check whether a folder exists on the computer's hard drive at the specified path. This action returns `true` (if the folder is found) or `false` (if the folder does not exist), in lowercase.

This action is often used as a precursor before performing operations such as creating a new folder, deleting a folder, or moving files into it, helping the script run smoothly and not abruptly stop due to path errors.

🎥 Watch the tutorial video: [Here](https://youtu.be/EH7olDLAb9c).

#### Configuration parameters
* Folder Path: The absolute path to the folder to check on the computer (e.g., `D:\GPM_Data`).
* Output variable: The name of the variable to store the check result (`true` or `false`).

#### Practical example: Check the Profile image storage folder before downloading

Suppose you have an automated script that downloads a profile picture from the internet to save in a separate folder for each Profile structured as: `D:\GPM_Data\Profile_1`. If the `Profile_1` folder has not been created on drive D, the subsequent image download action will fail immediately.

To handle this logic intelligently, you configure as follows:

* Step 1: Call the Folder exists action, fill in the folder path to check as `D:\GPM_Data\Profile_1`, and name the output variable `$isFolderReady`.
* Step 2: Use an If condition block to check: `$isFolderReady = "false"` (meaning this folder does not exist).
* Step 3: Inside the If block, call the Create folder action with the path `D:\GPM_Data\Profile_1` to have the system automatically create this folder.

Result: The script will automatically check first. If the folder does not exist, it will create it before proceeding to download the image, ensuring the flow runs safely and never crashes.

<figure><img src="../../.gitbook/assets/ff-13.png" alt=""><figcaption></figcaption></figure>