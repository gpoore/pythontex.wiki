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
   (pythontex_gallery.tex of gpoore as a good example)<br/>
  . compile it with your Tex distribution (don't forget "-escape-shell", plus "-8bit" options if xelatex),<br/>
  ... you have the normal "First pass list of errors, no worry)<br/>

  . launch the "WinPython Command Prompt.exe" of your winpython <br/>
  . from this dos window, type "pythontex.exe my_directory\testme.tex" and enter,<br/>
  .... pythontex create a subdirectory "my_directory\pythontex-files" with complementary files,<br/>
<br/>
  . rerun your Text file,<br/>
  .... the numpy graphic is there, it works \o/ !<br/>


