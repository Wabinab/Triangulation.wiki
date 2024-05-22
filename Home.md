The program could be downloaded from here: https://github.com/Wabinab/Triangulation/releases/tag/v1.0

### Basic How To Use
A more detailed FAQ is found in the [README](https://github.com/Wabinab/Triangulation/blob/main/README.md) of this repository. As for a more straightforward instruction: 

1. Create a template (**Compulsory!!!**)
2. Create a project, selecting the template you created. 

Violà that's it! 

As for how you use the template, how you use the project, it's up to you how you want to organize it. Feel free to abuse it if you need to; and if it breaks, you can always copy the `data` folder out (**backup this folder frequently if possible**) and download the program again to solve your problem. 

### How to Break the Program
If you delete anything in `cert`, if you remove `browser` folder without backup the `assets` folder, these will break the communication as both the fingerprint in the assets folder, and the files in the certificate folder, are updated on an automatic basis; and when you update the program separately, it may break. (Because one broke it like this so one knows)

If you delete anything in `data/temp_versioned` and one of your project is dependent on that file, GG! If none of your program depends on that file, good lah! Anything lost is lost, so **backup!!!** Anyways, deleting anything unexpectedly not from frontend website but from file explorer directly probably will break the program. That's a rule of thumb. 

You're more clever than one is, so you know more ways to break the program than one do. Do enthuse me if you found new ways of destroying the program. :)