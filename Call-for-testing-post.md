## Call for testing: Mari0: CE 1.5

I would like to announce a call for testing for the mari0-ce snap.  [Mari0: CE](https://github.com/Mari0-CE/Mari0-Community-Edition) is The open-source, community-driven counterpart to Alesan's Entities.

![Screenshot](https://cdn.staticaly.com/gh/Lin-Buo-Ren/mari0-ce-snap/e8f39125/snap/local/screenshots/main.png)

## How to install
[![Get it from the Snap Store](https://snapcraft.io/static/images/badges/en/snap-store-black.svg)](https://snapcraft.io/mari0-ce)

or, in a terminal:

    # If you haven't installed the snap before
    sudo snap install --channel=beta mari0-ce

    # If the snap is already installed
    sudo snap refresh --channel=beta mari0-ce
    
    # Connect the snap to optional security confinement interfaces #
    ## For allowing the game to use joystick ##
    sudo snap connect mari0-ce:joystick
    
    # Launch the application #
    snap run mari0-ce

## What to test

* Can you properly launch the game?
* Can you use the joystick for gameplay after connecting the snap to the `joystick` interface?
* Can you play your favorite map pack without errors?
* Do you notice any problems during running the game?

## How to contribute

Here's the source repository of the snap: <https://github.com/Mari0-CE/Mari0-Community-Edition>
