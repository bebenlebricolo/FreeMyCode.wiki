#Using FreeMyCode
First things first, you need to understand how FreeMyCode tool basically works.
As mentioned in the previous pages of this wiki, FreeMyCode uses some files to configure itself, build the text blocks to be added on top of all relevant files of your project directory, etc.

This step of configuration could be divided in 3 categories:
* User configuration files
  * License (or any piece of text) block you want to use
  * Custom tags, such as author's name, contributors, website url, etc. 
* FreeMyCode configuration files and resources (more or less "private" ; regular users may not modify those files)
  * File-type based data collection : gathers instruction for each supported languages
  * Pre-processed general use licenses (known as "Spectrums" in FreeMyCode's workflow)
  * Raw general use licenses
* Direct user input 
  * These inputs might be command line arguments as well as GUI-based parameters (NOTE: GUI is not implemented yet)

*Note: all necessary files are embedded in FreeMyCode installation folder, as well as templates to help the user to write his/her own configuration files.*

##Configure FreeMyCode
As you may have already noticed, new users may not start sending direct input to FreeMyCode. 
Instead, one may focus on writing / modifying the following configuration files:
 