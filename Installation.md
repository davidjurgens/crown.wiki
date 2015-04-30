CROWN is distributed as stand-alone dictionaries in the WordNet format, just
like WordNet 3.1.  If you use WordNet on the command line, installation is easy!
The software provided with WordNet lets you seamlessly change the dictionary
directory used by the software with the `WNSEARCHDIR` environment variable. Simply
download the CROWN data release archive and unpack it.  We refer to the directory that is unpacked from the downloaded archive file with the environment variable CROWN_HOME.   To install CROWN locally, set your `WNSEARCHDIR` environment variable to the location of its dictionary directory, e.g., export
    WNSEARCHDIR=$CROWN_HOME/dict

For a more permanent installation, simply replace the WordNet `dict` directory in
the directory where WordNet is installed with the CROWN dictionary.  On OS X, WordNet may be installed at `/opt/local/share/WordNet-3.0/`.  Simply replace the `dict/` subdirectory with that of CROWN:
    rm /opt/local/share/WordNet-3.0/dict/
    mv $CROWN_HOME/dict /opt/local/share/WordNet-3.0/

On some Linux systems, WordNet is installed in `/usr/share/wordnet/` with no explicit `dict` subdirectory.  In this case, the CROWN dictionary contents may be copied into this directory
     cp $CROWN_HOME/dict/* /usr/share/wordnet/
   
If you use libraries to interface with WordNet, CROWN can be used by providing
the path to the CROWN dict directory instead of the usual WordNet directory.  For example, here is how to use CROWN with the [JWI](http://projects.csail.mit.edu/jwi/) library:
     File crownDictDir = new File("/path/to/crown/dict/");
     IDictionary dict = new edu.mit.jwi.Dictionary(crownDictDir.toURI().toURL());
     dict.open();

