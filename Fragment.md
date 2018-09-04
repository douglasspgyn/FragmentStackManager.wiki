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

You can use _Options Menu_ too:

```kotlin
override fun onCreateOptionsMenu(menu: Menu?, inflater: MenuInflater?) {
    inflater?.inflate(R.menu.menu_fragment menu)
}

override fun onOptionsItemSelected(item: MenuItem?): Boolean {
    when(item?.itemId) {
        R.id.menu_settings -> Toast.makeText(context, "Settings", Toast.LENGTH_SHORT).show() 
    }
    return super.onOptionsItemSelected(item)
}
```

If you want do push another fragment just call the ```pushFragment```:

```kotlin
button.setOnClickListener {
    pushFragment(NewFragment())
}
```