We use Doxygen to generate the API documentation automatically.     


Install Doxygen following [link](http://www.stack.nl/~dimitri/doxygen/download.html#srcbin). Run doxygen command with [PySAR/docs/Doxyfile](https://github.com/yunjunz/PySAR/blob/master/docs/Doxyfile) to generate the API documentation in [html](https://github.com/yunjunz/PySAR/blob/master/docs/Manual-1.3_201803.html.zip) and latex format (to **$PYSAR_HOME/../PYSAR_docs** by default).   
    
    cd $PYSAR_HOME/docs
    /Applications/Doxygen.app/Contents/Resources/doxygen Doxyfile    

Generate hyperlinked PDF version of the API documentation ([link](https://github.com/yunjunz/PySAR/blob/master/docs/Manual-1.3_201803.pdf)) from latex:    

    cd $PYSAR_HOME/../PYSAR_docs/latex    
    make