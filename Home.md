#### What is this program?
This is a python script (CLI) that saves web pages content in .txt format.


#### Any prerequisites ?
have python and the different libraries used installed

#### how do i download a novel
[same process but in video](https://youtu.be/vCXrxTG8RJQ)


to download, 3 things to do:
* add the packages used to python with `pip install -r requirements.txt`
* add the novel to the input file
* execute the download function of the program

for exemple we will take the syosetu novel with the url:https://ncode.syosetu.com/n1217et/   
In the input.txt, we will add "n1217et;".   
If you want to, you can put the english name after the semi-colon (it will take the japanese name otherwise).   
![r](https://image.prntscr.com/image/8AY0wQWOQfqTNRfqg9Lejg.png)  
now that you've added the novel code input text, we havve to launch the script.   
launch your os command line console (go to the directory) and type "python archive_updater.py d"   
Wait till it's finished.   



#### how to update
open the os command line console, and type "python archive_updater.py u".   
It will update every novel folder in the novel_list folder.