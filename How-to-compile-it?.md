###Compile  

You may use Windows Command Line and make sure the ***g++***, which is the ***mingw32-make*** in your environment variables.  

Run `compile.bat` then you would get `BadukGO.exe`   

Just enjoy it!!  

###About static links  

Edit the `Makefile`. You can also use dynamic link library by replacing  
`CXXPARAM=$(CSTATLIB) $(CSTATSTD) $(CXXFLAGS)`  
with  
`CXXPARAM=$(CXXFLAGS)`  
to make the execution file smaller. But you may confirm that your system can link them correctly.  
