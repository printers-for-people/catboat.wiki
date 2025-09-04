This is how to install Catboat using KIAUH.

# Step 1: Install KIAUH normally

Download, install and setup KIAUH as you usually would.

See the [KIAUH GitHub project](https://github.com/th33xitus/kiauh) for full details.

# Step 2b: Switch to Catboat (KIAUH v6)

Open the KIAUH menu and do the following:

* Open the settings menu
* Switch Klipper source repository
* Add repository
* Enter "https://github.com/printers-for-people/catboat" as the URL
* Enter "main" as the branch name
* Save repository
* Select the new repository
* Go back to the main menu, you're done

# Step 2a: Switch to Catboat (KIAUH v5)

SSH in to your KIAUH device and run the following commands:

```
cd ~/kiauh
echo "https://github.com/Klipper3d/klipper,master" > klipper_repos.txt
echo "https://github.com/printers-for-people/catboat,main" >> klipper_repos.txt
```

Open the KIAUH menu and do the following:

* Open the settings menu
* Set a custom repository
* Select Catboat
* Go back to the main menu

# Step 3: Rebuild firmware

You will want to rebuild and reinstall the Klipper firmware.
KIAUH should have instructions on how to do this.