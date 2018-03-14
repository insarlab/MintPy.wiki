We use Doxygen to generate the API documentation automatically.     


Install Doxygen following [link](http://www.stack.nl/~dimitri/doxygen/download.html#srcbin). Run doxygen command with PySAR/docs/Doxyfile to generate the API documentation in html and latex format (to **$PYSAR_HOME/../PYSAR_docs** by default).   
    
    cd $PYSAR_HOME/docs
    /Applications/Doxygen.app/Contents/Resources/doxygen Doxyfile    

Generate hyperlinked PDF version of the API documentation from latex:    

    cd $PYSAR_HOME/../PYSAR_docs/latex    
    make