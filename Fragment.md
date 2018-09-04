For the Fragment is simple, you just need to extend ```BaseStackFragment``` and is done.

```kotlin
class FirstFragment : BaseStackFragment() {
}
```

To set the title of the Fragment is easy too, just call ```toolbarTitle```, but never forget that or your fragment title will be empty:

```kotlin
override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        toolbarTitle("My Fragment")
    }
```

If you want do push another fragment just call the ```pushFragment```:

```kotlin
button.setOnClickListener {
            pushFragment(NewFragment())
        }
```