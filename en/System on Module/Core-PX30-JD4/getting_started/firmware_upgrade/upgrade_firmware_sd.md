# SD Card Upgrade Firmware

This page describes how to upgrade PX30 firmware with a MicroSD card. Use only the card-making tool and image supplied for PX30 in the firmware package; follow the package documentation for the available tools and options.

## Preparatory Tools [step]

* Core-PX30-JD4 development board
* Host computer
* MicroSD card and USB card reader
* The SD card-making tool and compatible firmware image supplied in the PX30 firmware package

## Create an SD Upgrade Card [step]

1. Download and extract a firmware package for PX30, then identify the supplied card-making tool and SD upgrade image.
2. Insert the MicroSD card into a card reader and connect it to the host computer.
3. Open the card-making tool supplied with the firmware package, select the correct removable disk, select the SD upgrade firmware, and create the upgrade card as directed by the tool.
4. Wait for the creation to finish, then safely eject the MicroSD card.

## Upgrade from the SD Card [step]

1. Insert the prepared MicroSD card into the MicroSD slot on the development board.
2. Connect power to the development board and wait for the upgrade to complete as instructed by the firmware package.
3. Remove the MicroSD card after the upgrade completes, then power on the system again.

<Callout title="Note" type="warn">Creating an upgrade card rewrites the MicroSD card. Back up its data first. Not every PX30 firmware package supports SD card upgrade or SD boot; refer to the documentation for the actual firmware package.</Callout>