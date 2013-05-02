Pythontex can be nice to use with an usb-like python distribution, like for example, winpython.
<br/>
This allows to :<br/>
* limit your Python modules installed on your base pc to a minimum :<br/>
- python,<br/>
- pygmentize,<br/>
- pythontex.<br/>
* use pythontex with python 3.3 and python 2.7 complete distributions simultaneously.<br/>
<br/>
Procedure :<br/>
- initial test environment (whatever more recent of those software should work) :<br/>
  . Operating system : Windows vista 32bit,<br/>
  . Python version on the PC : 3.3.0,<br/>
  . Winpython Distributions : <br/>
        .. WinPython-32bit-2.7.3.3.exe, (python2.7, matplotlib, numpy, scipy, pandas, ...)<br/>
        .. WinPython-32bit-3.3.0.0beta2 (python3.3, matplotlib, numpy, scipy, pandas, ...)<br/>
  . Tex Distribution : TexLive 2012 <br/>
  . Tex Editor : Texmaker 4.01 (usb)<br/> 
  . Compilation method : xelatex -8bit -shell-escape -synctex=1 -interaction=nonstopmode %.tex <br/>
- install "pythontex" the standard way on your pc,<br/>
- for convenience, copy pythontex.exe executable in the same directory as python.exe (C:\Python33 in this  test case)<br/>
<br/>
- Usage :<br/>
  . prepare a my_directory\testme.tex file with numpy functions, which is only in your winpython<br/>
   (use the standard pythontex_gallery.tex as the proof-of-concept example)<br/>
"First pass" : <br/>
  . compile it with your Tex distribution (don't forget "-escape-shell", plus "-8bit" options if xelatex),<br/>
  ... you have the normal "First pass" big list of errors, which is normal :<br/>
      . "Package pdftex.def Error: File `myplot.pdf' not found" = the matplotlib is not generated yet,<br/>
      . "Package PythonTeX Warning: Missing autoprint content on input line 78" = the running result of the python code to prepare by pythontex is not ran et<br/>
      . "Package PythonTeX Warning: Non-existent Pygments content on input line 180" = the python code to prepare by pythontex is not prepared yet <br/>
      . "Package PythonTeX Warning: Non-existent printed content on input line 216" = the running result of the python code to prepare by pythontex is not ran yet<br/>
      . .... about 40 NORMAL errors for the First pass of the standard example. <br/>
             DON'T PANIC ! Everything is normal
 <br/>
"Second pass" : <br/>
  . launch the "WinPython Command Prompt.exe" of your winpython <br/>
  . from this dos window, type "pythontex.exe my_directory\testme.tex" and enter,<br/>
  .... pythontex create a subdirectory "my_directory\pythontex-files" with complementary files,<br/>
<br/>
  . rerun your Text file,<br/>
  .... the numpy graphic is there, it works \o/ !<br/>
<br/>

Nota Bene : 
If you have non-ascii (french,...) characters, it works less good with winpython 2.7 :<br/>
"""<br/>
PythonTeX error<br/>
    Non-ascii character(s) near line 105<br/>
    Non-ascii characters are not allowed in console environments under Python 2<br/>
"""<br/>