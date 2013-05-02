Pythontex can be used with usb-like python distributions.
<br/>
This allows to :<br/>
* restrict the Python modules installed on your base pc to a minimum :<br/>
    - python,<br/>
    - pygmentize,<br/>
    - pythontex.<br/>
* use pythontex simultaneously with : <br/> 
    - a python 2.7 complete scientific Python distribution,<br/>
    - a python 3.3 fully Unicode scientific Python distribution.<br/>
<br/>

Procedure :<br/>
* initial test environment (more recent versions should work) :<br/>
    - Operating system : Windows vista 32bit,<br/>
    - Python version on the PC : 3.3.0,<br/>
    - Winpython usb Distributions unpacked somewhere on the pc : <br/>
        .. WinPython-32bit-2.7.3.3.exe, (python2.7, matplotlib, numpy, scipy, pandas, ...)<br/>
        .. WinPython-32bit-3.3.0.0beta2 (python3.3, matplotlib, numpy, scipy, pandas, ...)<br/>
    - Tex Distribution : TexLive 2012 <br/>
    - Tex Editor : Texmaker 4.01 (usb) (with fast compilation = xelatex+pdf) <br/> 
    - Compilation method : xelatex -8bit -shell-escape -synctex=1 -interaction=nonstopmode %.tex <br/>
* installation of pythontex :<br/>
    - install "pythontex" the standard way on your pc,<br/>
    - for convenience, copy pythontex.exe executable in the same directory as python.exe (C:\Python33 in our test case)<br/>
<br/>
* working with both Python Distributions :<br/>
    - prepare a my_directory\testme.tex file using functions only in your winpython distributions :<br/>
        .. suggestion : use the standard pythontex_gallery.tex as your first proof-of-concept example,<br/>
    - "First pass" : <br/>
        .. compile it with your Tex distribution (don't forget "-escape-shell", plus "-8bit" options if xelatex),<br/>
        .. the "First pass" will generate a big list of errors, which is normal :<br/>
          ... "Package pdftex.def Error: File `myplot.pdf' not found" = the matplotlib is not generated yet by pythontex,<br/>
          ... "Package PythonTeX Warning: Missing autoprint content on input line 78" = the running result of the python code to prepare by pythontex is not ran et<br/>
          ... "Package PythonTeX Warning: Non-existent Pygments content on input line 180" = the python code to prepare by pythontex is not prepared yet <br/>
        .. "Package PythonTeX Warning: Non-existent printed content on input line 216" = the running result of the python code to prepare by pythontex is not ran yet<br/>
        .. .... about 40 NORMAL errors for the First pass of the standard example. <br/>
             DON'T PANIC ! Everything is normal
 <br/>
    - "Second pass" : <br/>
        .. launch the "WinPython Command Prompt.exe" of your winpython <br/>
        .. from this dos window, type "pythontex.exe my_directory\testme.tex" and enter,<br/>
        ..  .... pythontex create a subdirectory "my_directory\pythontex-files" with complementary files,<br/>
<br/>
    - "Second pass" : <br/>
        .. just re-run your .tex file,<br/>
        .. all the 40 errors are gone, the .pdf is generated with its graphic : it works \o/ !<br/>
<br/>

Nota :<br/> 
If you have non-ascii (french,...) characters in the python code in your .tex file :<br/>
   * pythontex will work great with winpython 3.3,<br/> 
   * but, pythontex will generate errors with winpython 2.7, and :
    - the associated part of the pdf will contain "?? PythonTeX ??" instead of the whished result with non-ascii characters.<br/>
    - Typicall "Second pass" error will be : <br/>
........<br/>
    PythonTeX error<br/>
        Non-ascii character(s) near line 105<br/>
        Non-ascii characters are not allowed in console environments under Python 2<br/>
........<br/>