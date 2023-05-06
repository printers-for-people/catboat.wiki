This is how to install Catboat using KIAUH.

# Step 1: Install KIAUH normally

Download, install and setup KIAUH as you usually would.

See the [KIAUH GitHub project](https://github.com/th33xitus/kiauh) for full details.

# Step 2: Add the Catboat repository

SSH in to your KIAUH device and run the following commands:

```
cd ~/kiauh
echo "https://github.com/Klipper3d/klipper,master" > klipper_repos.txt
echo "https://github.com/printers-for-people/catboat,main" >> klipper_repos.txt
```

# Step 3: Install Catboat

Open the KIAUH menu and do the following:

* Open the remove menu
* Remove Klipper
* Go back to the main menu once done

* Open the settings menu
* Set a custom repository
* Select Catboat
* Go back to the main menu

* Open the install menu
* Install Klipper

# Step 4: Rebuild firmware

You will want to rebuild and reinstall the Klipper firmware.
KIAUH should have instructions on how to do this.

# Step 5: Put Moonraker in debug mode

Moonraker will mark the Catboat install as an invalid version of Klipper.
You can ignore this, but if you want to use Moonraker to update Klipper you can do this step.

SSH in to your KIAUH device and run the following commands:

```
sudo sed -i 's/MOONRAKER_ARGS="\(.*\)"/MOONRAKER_ARGS="\1 -g"/g' printer_data/systemd/moonraker.env
sudo systemctl restart moonraker
```

This will add the "-g" option to the Moonraker environment file then restart Moonraker.