# Summer School checklist

## Laptops and such

### Mandatory for everyone 

 * Get a GitHub account if you do not have one already (normal and educational accounts are free https://education.github.com/ ). 

 * Ensure your laptop has the following capabilities
   - SSH terminal
   - X window forwarding for SSH (requires an Xserver, e.g. Xming for Windows users)
   - Some image viewer
   - Pdf reader 

 * We suggest also that you install [VirtualBox](https://www.virtualbox.org/) and download the provided [virtual machine image](https://kannu.csc.fi/s/kQwfHTq2MA2J9MB) (1.8 GB). This allows you to work locally if CSC supercomputers become unavailable. VirtualBox works on Windows, Mac and Linux.
   - Once you have installed VirtualBox and downloaded the `CSCSummerSchool19.ova` image you can import the image via `File` -> `Import Appliance...`

### Required for working locally 

If you prefer coding on your laptop rather than on a supercomputer platform, ensure you have the following installed:
   - gcc and gfortran (4.8 or later, 9.x or 10.x preferred)
   - MPI library, e.g. OpenMPI or MPICH
   - git
   - Text editor (emacs, vim, gedit)
   - libpng 

You can naturaly work locally also with above Virtual machine image.

### Convenient to have 

   - ImageMagick
   - meld (graphical tool to diff and merge files) 

We hope that we do not have to spend time on providing support for software installations during the exercise sessions! Please have your laptop set up and tested before departing.

## Linux skills

Below is a list of topics and Linux commands that you should be familiar with before the course.

 * Remote access
   - Using ssh to log into a computer
   - X11 window forwarding (ssh -X)  
   - Using scp to copy files and directories to/from a computer 

 * Basic understanding of UNIX shell
   - Adding, deleting, copying and moving files and directories (cp, mv, rm, rmdir, mkdir)
   - File and directory permissions and changing them (chmod)
   - Navigating in the directory tree (ls, pwd)
   - Displaying the contents of a file (cat, more, less)
   - Looking up manual pages (man) 
   - The purpose and basic usage of the "module" command

 * Process management
   - Viewing running processes (ps, top)
   - Running processes in the background (Ctrl-Z, bg, fg)
   - Terminating processes (kill) 

 * Setting environment variables (export)
   - Purpose of PATH and LD_LIBRARY_PATH environment variables 

 * Editing files
   - Basic usage of one of the following text editors: Emacs, vim, nano, gedit

 * What is a compiler and a linker

If you feel uncomfortable with some of the above, here are links for fast self-study:
 * Learn UNIX in 10 minutes - http://freeengineer.org/learnUNIXin10minutes.html
 * Comprehensive tutorials on UNIX commands - http://www.ee.surrey.ac.uk/Teaching/Unix/