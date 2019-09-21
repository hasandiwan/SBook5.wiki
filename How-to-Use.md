The way to go seems to be to wrap this in [JNI](https://www3.ntu.edu.sg/home/ehchua/programming/java/JavaNativeInterface.html). Java can handle URLs and emails without crossing the JNI barrier, leaving only numbers, street addresses, and differentiating between names and companies to be dealt with.

I've taken a look through the libsbook code. While it is not the cleanest, it does seem that the name/company determination is done through calling the smartSortName function. This function takes the first line of an entry, the atomized *words* in the line, and a integer which serves as a flag to store whether the line is a person or not.

For telephone numbers, the function parse_telephone is called. This is a function in flex, which will probably require further examination.

Ditto for addresses, though the flex grammar is a lot more complex. When we get to the stage where it matters, I can adumbrate on it further.