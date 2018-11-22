Thingfilters are special. And the reason for that is the cheap way they were implemented. You can't distinguish thingfilters one from another without enumerating their content and they don't hold a reference to object, that uses them. And this is a big issue. In order to not duplicate thingfilters, that might contain a hell lot of stuff, over the network just to find proper instance, we're forced to do it in a bit dirty way : we need tell the system that the object, that uses the thingfilter, is going to, well, modify the thingfilter! This is done via adding object into a special stack BEFORE thingfilter modification : 

```CSharp

```