These are instructions for new developers. You can develop on Linux or Mac, though these instructions are easier for Mac.

## Step 1. Get tools ##

Do these steps in order.

**Python 2.7**
  * Linux: Try running `python2.7` to see if you already have it.  If not, go to the [http://www.python.org/download/releases/2.7.3 Python site], download, and install.
  * Mac: Nothing to do; it's already installed.

**Java 7**
  * All platforms: Try `java -version` to see what you have. If you don't see "version 1.7" then [http://www.oracle.com/technetwork/java/javase/downloads/index.html download from Oracle] and install.

**Mercurial**
  * Ubuntu Linux: `sudo apt-get install mercurial`
  * Mac or other Linux: Go to the [http://mercurial.selenic.com/ Mercurial site], download, and install.  Close any existing terminal windows.

**make**
  * Linux: Nothing to do; it's already installed.
  * Mac: Go to http://developer.apple.com/downloads, download Command Line Tools for XCode, and install. You will need to obtain a (free) Apple developer ID in order to download.

**Closure Compiler and Library**
  * All platforms:
    * Make a local clone of the Closure library in your $HOME directory by typing:
{{{
git clone https://github.com/google/closure-library.git closure
}}}
      * The directory $HOME/closure should now exist.
    * Download [http://dl.google.com/closure-compiler/compiler-latest.zip the compiler zip file] and unzip it in $HOME/closure (ignore the warning about overwriting README).
      * $HOME/closure/closure/goog and $HOME/closure/compiler.jar should now exist.

**App Engine SDK 1.8 for Python** (note, some versions below 1.7.6 have bugs!)
  * All platforms:
      * Download [http://googleappengine.googlecode.com/files/google_appengine_1.8.9.zip the SDK zip file].
      * In your $HOME directory, unzip the zip file.
      * $HOME/google_appengine/dev_appserver.py should now exist.

**py.test** (optional, but recommended)
  * All platforms: In a terminal window, type: `sudo easy_install-2.7 pytest`

**Google JS Test**

  * Linux: See [InstallingGjstestOnUbuntu instructions for Ubuntu] or [https://code.google.com/p/google-js-test/wiki/Installing general instructions].
  * Mac: Go to the [https://drive.google.com/#folders/0Bx3lspqM75QyUm45VjAzal83N0E downloads folder] and download gjstest-kegs.tar.gz.  Unpack it in /usr/local with the following commands:
{{{
cd /usr/local
sudo tar xvfz ~/Downloads/gjstest-kegs.tar.gz
}}}
      * This will put libraries in /usr/local/Cellar and add symlinks to /usr/local/lib and /usr/local/bin.  You may need to add /usr/local/bin to your $PATH.

## Step 2. Get the code ##

 * Create a text file at $HOME/.hgrc containing these two lines (fill in your name and e-mail address):
{{{
[ui]
username = John Doe <john@example.com>
}}}

 * Make a local clone of the code repository (this assumes you want to put the code in a directory called `googlecrisismap`):
{{{
hg clone https://code.google.com/p/googlecrisismap
}}}

Questions about Mercurial?  Check out the [http://mercurial.selenic.com/wiki/QuickStart quickstart guide].

## Step 3. Build the app ##

Go into the `googlecrisismap` directory you created in Step 2 and type `make`.

## Step 4. Test the app ##

To run all the tests: `make test`

You can run a single JS test continuously (~3-4 times per second) while you edit.  For example: `tools/ctest map_model_test`

## Step 5. Try the app! ##

 * Type: `tools/run` or, if you have made code changes, rebuild and run by typing `make run`

 * Visit http://localhost:8000/maps in a browser.

 * The first time you visit the page, you will see a list of test sign-in options. Choose either an 'alpha.test' or 'beta.test' user and click 'Sign in'.

 * Dismiss the welcome pop-up.

 * You will need to set up a domain before you can create a map. Click the 'Create domain alpha.test' (or beta.test) link in the left navigation bar. Alternatively, you can click the red 'Create map' button and then click the 'Setup alpha.test' (or beta.test) button.

 * Click 'OK' on the domain administration popup.

 * Click 'Create map' to start editing a new map.