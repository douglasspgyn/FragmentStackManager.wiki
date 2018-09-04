**Fragment Stack Manager** is an Android library written in Kotlin to facilitate work with Fragment Stack. Your app gonna work just like Instagram and a lot of other apps in order to improve the user experience.

Using that lib the Activity is just "a holder" for the fragments, remember that!

With that in mind never forget to set the _title_ and the _options menu_ inside each fragment, if needed.


# How to use

First, create the activity that gonna host the Bottom Navigation/Stack and follow the [Activity tutorial](https://github.com/douglasspgyn/FragmentStackManager/wiki/Activity).

Done that, follow the [Fragment tutorial](https://github.com/douglasspgyn/FragmentStackManager/wiki/Fragment).

Now you can build and test you app 😆 

We create some extensions so you can call ```pushFragment()``` and ```popFragment()``` whenever you have a ```Context``` (inside some Adapter, for example).