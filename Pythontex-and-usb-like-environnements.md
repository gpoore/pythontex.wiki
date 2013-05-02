Pythontex can be nice to use with an usb-like python distribution, like for example, winpython.

This allows to limit your Python modules installed on your pc to a minimum :
- python,
- pygmentize,
- pythontex.

Procedure (tested for pythontex0.11, TexLive 2012, WinPython-32bit-3.3.0.0beta2, xetex compilation method):
- install "pythontex" the standard way on your pc,
- for convenience, copy pythontex.exe executable in the same directory as python.exe (C:\Python33 for example)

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


