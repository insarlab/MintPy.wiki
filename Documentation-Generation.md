We use Doxygen to generate the API documentation automatically.     


Install Doxygen following [link](http://www.doxygen.nl/download.html). Run doxygen command with [MintPy/docs/Doxyfile](https://github.com/insarlab/MintPy/blob/master/docs/Doxyfile) to generate the API documentation in html and latex format (to **$MINTPY_HOME/../MINTPY_docs** by default).   

```
cd $MINTPY_HOME/docs
/Applications/Doxygen.app/Contents/Resources/doxygen Doxyfile    
```

Generate hyperlinked PDF version of the API documentation from latex:    

```
cd $MINTPY_HOME/../MINTPY_docs/latex    
make
```
