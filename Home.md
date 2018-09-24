Welcome to the Capstone wiki!

RF tool

This tool is to be designed to assist sales persons in generating a 
complete RF system for television broadcast. There is currently no existing
tool that provides system validation.

This program is being written completely from scratch and we have set 
our first milestone to provide the following functionality:

	* Allow user to select from a list of transmitters
	* Allow user to select if the customer needs/wants
		- aux. transmitter connection
		- aux. antenna connection
		- antenna sweep port
	* The tool will generate a report for the sales
	  person containing
		- items list of all components
		- an RF diagram representing 
		  the selected system config.

As we progress we plan to add more functionality to the like power
handling, and line size matching. We will also continue to update the
wiki as the project progresses.

Libraries researched for this project:
Windows.h

Using the Windows API (application programming interface) allows us to have a GUI of some sort rather than the traditional console. This library will allow us to have checkboxes, drop down boxes, and etc.