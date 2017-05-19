(If you know C++ and you want to help with the Isotope project, you're in the right place)

*   [Getting the source from CVS](#CVS)
*   [Building it](#Building)
*   [Code Structure](#Structure)

<font size="4">**<a name="CVS"></a>Getting the source from CVS**</font>

*   **Windows...**
    *   Anonymously...
        1.  First please consider not being anonymous.  We're nice people.  If you send us email you just might find out that it's more productive to work _with_ us.  Maybe you'll discover that we're already working on the feature you want.  Or maybe we'll like you so much that we'll offer you a job working on this project.  Maybe not, but it won't hurt to try it the friendly way.  If you still want to do it anonymously, proceed to the next step.
        2.  Install Tortoise CVS
        3.  Open the folder where you want the source to go.  Right-click, and click on "CVS Checkout"
        4.  Set the Protocol to "Password server (:pserver:)
        5.  Set the Server to "cvs.sourceforge.net"
        6.  Set the Repository Folder to "/cvsroot/isotope"
        7.  set the User name to "anonymous"
        8.  set the Module to "isotope"
        9.  Click OK.  Go make yourself a sandwich, this may take a while.
    *   The friendly way...
        1.  Become a developer on the project
            1.  Get an account on SourceForge.net
            2.  Send mail to Mike Gashler (or another admin on the Isotope project), introduce yourself, and ask him to give you developer access to the Isotope project.  You can do the next few steps while waiting for his reply.
        2.  Install Tortoise CVS
            1.  I got the installer for Tortoise CVS from [http://www.tortoisecvs.org/download.shtml](http://www.tortoisecvs.org/download.shtml)
            2.  Install it
        3.  Install Putty, PuttyGen, and Pageant.  (I got the installer from [http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html](http://www.chiark.greenend.org.uk/~sgtatham/putty/download.html).  Don't just get putty.exe, get the installer because it installs PuttyGen and Pageant too.  You can get them all individually, but the installer is the easiest way to go.)
        4.  Make a key using PuttyGen.  Here's how it worked when I last did it:
            1.  Press "Generate"
            2.  Wiggle the mouse for a while, then enter a password
            3.  Save the private key on your machine somewhere.  (Don't close PuttyGen yet until after you do the next step.)
        5.  Notify SourceForge about your key.  Here's how I did it:
            1.  Copy the public key from the box in PuttyGen.  (It's at the top)
            2.  Go to your account maintenance page ([https://sourceforge.net/account/](https://sourceforge.net/account/))
            3.  Click on "Edit SSH Keys for Shell/CVS"
            4.  Paste your key in the window and press "Update"
            5.  Wait about 20 minutes for SourceForge to propagate it.  (You can do the next step while you're waiting)
        6.  Have Pageant serve your key.  Here's how it worked when I last did it:
            1.  Run Pageant
            2.  Press "Add Key"
            3.  Point it to the private key file you saved
            4.  Enter your password
            5.  Press "Close" (Pageant keeps running)
        7.  Check out the Isotope source tree
            1.  Open the folder where you want the source tree to go
            2.  Right-click, and click on "CVS Checkout"
            3.  Choose "Secure Shell (:ext:)" in the Protocol combo-box
            4.  Enter "cvs.sourceforge.net" in the Server box (don't include the quotes)
            5.  Enter "/cvsroot/isotope" in the repository folder box
            6.  Enter your username in the User name box
            7.  Enter "isotope" in the module box
            8.  Hit OK. If a security alert dialog pops up, press "Yes"
            9.  Enter your password when it asks for it
            10.  When it says "Success, CVS operation completed", hit OK
*   **Linux...**
    *   Anonymously...
        1.  First please consider not being anonymous.  We're nice people.  If you send us email you just might find out that it's more productive to work _with_ us.  Maybe you'll discover that we're already working on the feature you want.  Or maybe we'll like you so much that we'll offer you a job working on this project.  Maybe not, but it won't hurt to try it the friendly way.  If you still want to do it anonymously, proceed to the next step.
        2.  The most up-to-date instructions will be on the SourceForge project page under the CVS tab, but I'll copy them here for convenience...
        3.  Open a shell window and change to the folder where you want it to go.
        4.  <tt>cvs -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/isotope login</tt>
        5.  <tt>cvs -z3 -d:pserver:anonymous@cvs.sourceforge.net:/cvsroot/isotope co -P isotope</tt>
    *   The friendly way...
        *   The most up-to-date instructions will be on the SourceForge project page under the CVS tab.  Just look there.
*   **Mac OSX...**
    *   I've never really tried getting the source from CVS on Mac.  My guess is that the Linux instructions will work just fine.  If you find out for sure, please send us mail so we can update this information.  Good luck.

<font size="4">**<a name="Building"></a>Building it**</font>

*   Windows...
    *   Visual Studio 6
        *   open Isotope\src\Isotope\test.dsw
        *   Set the active configuration to "test -- Release"
        *   Press F7 to start building
    *   Visual Studio 7
        *   open Isotope\src\Isotope\test.sln
        *   Set the active configuration to "test -- Release"
        *   Press Ctrl-Shift-B to start building
*   Linux...
    *   GNU Make with G++
        *   cd Isotope/src/Isotope
        *   make opt
    *   KDevelop
        *   oops, it looks like I accidentally deleted kdevelop project file.  Well, it's easy to make another one.  KDevelop just wraps around make anyway.  todo: update these instructions after you restore the kdevelop project file and check it in.
*   Max OSX...
    *   I ported Isotope to Mac OSX a long time ago, but I haven't been maintaining it so it probably doesn't even build on Mac anymore.  I never resolved all of the endian issues.  Hmm, maybe I won't bother now since Mac is moving to the Intel platform.  Well anyway, if you'd like to help us port this thing to Mac again, we'd really appreciate it.

**<font size="4"><a name="Structure"></a>Code Structure</font>**

*   Isotope - The game engine. This is the only module that was developed at EduMetrics. The other modules were all take from existing open source code.  This module contains all the logic specific to Isotope game.
    *   Model - All the data pertaining to your character, possessions, the map you are currently visiting, objects on the map, etc.
        *   Network Connections - This manages communication with the server  It is responsible for keeping the client realm in sync with the server's realm.
            *   NRealmProtocol - The language used to communicate with the server
            *   NRealmPacket - The base class from which all packets in the protocol derive
        *   MGameClient - The model for the client
        *   MRealmServer - The model for the server
        *   MRealm - Represents a map/world/game page
        *   MObject - Wraps an object in the game.  Since game objects are scripted in the Gash language, this class actually wraps a Gash object.
        *   MStore - Classes for storing artwork, animations, and sound files
        *   MScriptEngine - The glue between Isotope game and the Gash scripting language.  This contains most of the code for calling from C++ to Gash and from Gash to C++.
    *   View - All the code for drawing graphics to the screen.  The view is organized as a layered collection of ViewPorts.
        *   VGame - The main view port for the game
        *   VMainMenu - The view port for the main pop-up menu
        *   VServer - The view port that shows server load
    *   Controller - All the logic for what to do when the user clicks the mouse, presses a key, etc.
*   SDL - Simple DirectMedia Layer.  This is a cross-platform library for directly accessing video memory and input devices.  It provides the basic functionality necessary to develop a video game.  It's distributed under the LGPL license.
*   GClasses - A library of generally useful C++ classes.
    *   GHashTable - a hash table class
    *   GArray - a dynamic array class
    *   GEZSocket - a class that makes network communication easy
    *   GImage - a class for representing an image
    *   GHttp - a class for transferring files via the http protocol
    *   GWidgets - classes for various GUI form objects
    *   etc.
*   Gash - The scripting language that we use for scripting the logic of our game page
    *   GashEngine - The engine that runs the Gash scripts.
        *   GVM - The virtual machine that interprets the scripts
        *   GCompiler - The compiler
        *   Library - An abstraction of a compiled Gash script
        *   GObject - The base class from which all Gash objects derive
        *   EClass - Represents a class in a Gash script
        *   EMethod - Represents a method in a Gash script
        *   etc.
    *   GashLib - A library of generic C++ functions that can be called from Gash scripts
    *   GashSDL - C++ functions that can be called from Gash scripts that call into various functions in the SDL library