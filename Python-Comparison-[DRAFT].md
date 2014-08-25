Python is considered to be an excellent teaching language because of its clear syntax and structure. Python is typically used for non-graphic applications. It doesn't have a native graphics library, but graphics applications may be created by using graphics toolkits, some of which are cross-platform.

Python is the product of a community effort, rather than a corporate project. Python was originated by the benevolent dictator Guido van Rossum. The language is characterized by a small syntax and huge variety of modules which extend the possibilities of the language. 


{|cellpadding="10" width="100%"
!align="left" |Data
|- style="font-style:italic;" 
|width="50%" | Processing || width="50%" | Python
|- style="background-color:#dddddd;"
|int x = 70; // Initialize<br />x = 30; // Change value || x = 70 # Initialize<br />x = 30 # Change value
|-
|float x = 70.0;<br />x = 30.0; || x = 70.0<br />x = 30.0 
|- style="background-color:#dddddd;"
|int[] a = {5, 10, 11};<br />a[0] = 12; // Reassign || # For this simple comparison, a "list" in python<br /># may be used like the "array" example in<br /># Processing shown to the left. A "list" in python<br /># is more similar to an ArrayList in Processing<br /># than a primitive array<br />a = [5, 10, 11] # Create a list<br />a[0] = 12 # Reassign<br />
|-
| || 
|-
!align="left"|Control
|- style="font-style:italic;"
|Processing || Python
|- style="background-color:#dddddd;"
|// In Processing, draw() is called repeatedly,<br />// acting like an infinite while loop<br />// whose condition is always true.<br />void draw() { <br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements <br />} || while 1:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|-
|while (a < 10) {<br/>&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br/>} || while a < 10:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|- style="background-color:#dddddd;"
|for (int a = 0; a < 55; a++) {<br/>&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br/>} || for a in range(55):<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|-
|for (int a = 45; a < 55; a++) {<br/>&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br/>} || for a in range(45, 55):<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|- style="background-color:#dddddd;"
|if (c==1) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br>  } || if c == 1:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|-
|if (c!=1) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br />} || if c != 1:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|- style="background-color:#dddddd;"
|if (c < 1) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br />} || if c < 1:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|- 
|if (c >= 1) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br />} || if c >= 1:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|- style="background-color:#dddddd;"
|if ((c >= 1) && (c < 20)) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements<br />} || if c >= 1 and c < 20:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements
|-
|if (c >= 20) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements 1<br />}<br />else if (c == 0) {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements 2<br />}<br />else {<br />&nbsp;&nbsp;&nbsp;&nbsp;// Statements 3<br />} || if c >= 20:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements 1<br />elif c == 0:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements 2<br />else:<br />&nbsp;&nbsp;&nbsp;&nbsp;# Statements 3
|}


This translation was created by Walter Aprile, jc-denton, and toxi.
