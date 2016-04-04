In order to preserve runtime on our local machines I have made a few changes and initial setup will require you to either go through the Professors guide for setting up Pintos or run through this guide, but this guide assumes you have run through the professors guide already.
# Do This Before removing the old Pintos you downloaded #
### Preserving locally required files ###
1. Navigate to the pintos home directory in a terminal (the default if you cloned is pintos_anon)
2. Run these commands in your terminal:
`gedit src/threads/Make.vars
gedit src/utils/Makefile
gedit src/utils/Pintos.pm
gedit src/utils/pintos
gedit src/utils/pintos-gdb`
3. Ensure each of those file opened in your gedit window. This is to preserve them when we delete the Pintos you have.

## DO NOT CLOSE GEDIT OR THESE FILES ##

### Deleting your old Repo ###
4. Open your file viewer and go to the directory just before the pintos home (ie You are able to click on pintos_anon or whatever you renamed it to from this directory).
5. Delete the pintos home directory (default is pintos_anon)

### Cloning your new repo ###

6. In a terminal go to the directory where you just were in file viewer
7. Clone this repo:
`git clone https://github.com/cjd2951/POS1.git`

# Do this After cloning the new repo #

### POS1 is now the home directory for Pintos and will be assumed from here on ###

8. In your gedit window where all of those files you opened are do the following
* In Make.vars click file save as and save this in POS1/src/threads/ with the name Make.vars
* In Makefile click file save as and save this in POS1/src/utils/ with the name Makefile
* In Pintos.pm press ctl + f and search for your old pintos home (ie pintos_anon) one record should come up replace "pintos_anon" with POS1. Then click file save as and save this in POS1/src/utils/ with the name Pintos.pm
* In pintos press ctl + f and search for your old pintos home (ie pintos_anon) one record should come up replace "pintos_anon" with POS1. Then click file save as and save this in POS1/src/utils/ with the name pintos
* In pintos-gdb press ctl + f and search for your old pintos home (ie pintos_anon) one record should come up replace "pintos_anon" with POS1. Then click file save as and save this in POS1/src/utils/ with the name pintos-gdb
9. In your file viewer navigate to POS1/src/utils/ and right click on pintos-gdb click properties and in the permissions tab make sure "Allow executing file as program" is checked.
10. In your file viewer navigate to POS1/src/utils/ and right click on pintos click properties and in the permissions tab make sure "Allow executing file as program" is checked.
11. Run: 
`gedit ~/.bashrc`
12. In your bashrc file press ctl + f and search for your old pintos home (ie pintos_anon) one record should come up replace "pintos_anon" with POS1. Save your bashrc file.
13. In a terminal run:
`source ~/.bashrc`
14. In a terminal navigate to POS1/src/threads/build and run:
`make clean`
15. Run:
`make check VERBOSE=1`
This will take some time, but we want to make sure everything is working properly.
16. If you failed 20 of 27 tests your setup was successful.