# Desktop Icon
## Executable Program
To create an executable desktop icon, you first need to create a program which will run when the icon is opened, such as [stats.sh](https://github.com/marcusprice/ITC-136/blob/master/stats.sh).

## Icon Image
Then you need to find an [icon](https://github.com/marcusprice/ITC-136/blob/master/mustache.png) (either jpg or png) and save that file to the desktop.

## Icon File
After you have an icon and program, you then create an icon which will execute your program on the desktop like in [stats.desktop](https://github.com/marcusprice/ITC-136/blob/master/stats.desktop). Be sure to save the location of the file and executable in this file.

## Permissions
Before you run your program, you will need to change the permissions with the chmod command. You can enter chmod 777 stats.desktop into the command line to give it full permissions.

## Results
You should now see an icon with your image on the desktop which will execute your program upon opening.