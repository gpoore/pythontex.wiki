Pythontex can be used with usb-like Python distributions. This allows to :<br/>
* restrict the Python modules installed on your base pc to the minimum :<br/>
    - pygmentize,<br/>
    - pythontex.<br/>
* use pythontex simultaneously with : <br/> 
    - a python 2.7 complete scientific Python distribution,<br/>
    - a python 3.3 fully Unicode scientific Python distribution.<br/>
<br/>

Procedure :<br/>
* initial test environment (more recent versions should work) :<br/>
    - Operating system : Windows vista 32bit,<br/>
    - Python version installed on the PC : 3.3,<br/>
    - an usb Python distribution :  WinPython-32bit-3.3.1.0 , WinPython-32bit-2.7.3.3, ...<br/>
    - Tex Distribution : TexLive 2012 <br/>
    - Tex Editor : Texmaker 4.01 (usb) (with fast compilation = xelatex+pdf) <br/> 
    - Compilation method : xelatex -8bit -shell-escape -synctex=1 -interaction=nonstopmode %.tex <br/>
* installation of pythontex :<br/>
    - install "pythontex" the standard way on your pc,<br/>
    - for convenience, copy pythontex.exe executable in the same directory as python.exe (C:\Python33 in our test case)<br/>
<br/>
* working :<br/>
    - prepare a my_tests\testme.tex file using functions only in your winpython distribution(s) :<br/>
        (sugestion : use a copy of the demo file pythontex_gallery.tex for your first try)<br/>
    - "First pass" : <br/>
        .. compile it with your Tex distribution (with "-escape-shell", plus "-8bit" options if xelatex),<br/>
        .. The "First pass" will generate a NORMAL big list of errors and warnings, because the "Second pass" didn't occure yet.<br/>

    - "Second pass" : <br/>
        .. launch the "WinPython Command Prompt.exe" of your winpython <br/>
        .. from this dos window, type "pythontex.exe my_directory\testme.tex" and enter,<br/>
        ..  .... this will create 3 files directly in my_directory, and a subdirectory "my_directory\pythontex-files" with complementary files.<br/>

    - "Third pass" : <br/>
        .. just re-compile your .tex file,<br/>
        .. all the errors are gone, the .pdf is generated with its graphic : it works \o/ !<br/>
<br/>

WARNING : pythontex won't work with winpython 2.7, if you have non-ascii characters in your python code.<br/>
