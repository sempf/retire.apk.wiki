Retire dot apk is all about looking at compiled android apps for out-of-date components.  It's pretty simple.  It reverses the APK (it's just a zip) and then checks version numbers the components and compares then with either lists of known vulnerable components or just against the most up to date version.

It's clearly not done yet, but it's a labor of love, and more important now than ever.

The plan is just to dig through the list of files in the apk and compare them to known out of date files. There is a json file that will have to be manually kept up to date for now until I come up with a better way (how does retire.js do it?).  

Anyway, on to more secure Android apps!