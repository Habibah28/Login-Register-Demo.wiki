To move from an activity to another can be handled using onClickListener of a button. Make sure you already, in layman term, 'tell' the activity which button to use from it's layout by using findViewById.

For example,

`Button your_button = (Button) findViewById(R.id.your_button_id_in_layout);`

You should 'tell' the activity the button, when clicked, what will happen. In this example, it will start another activity.

`your_button.setOnClickListener(this);`

In Android Studio, **this** will have red jagged line. When you click it, a red bulb will appear at the leftmost of the code. Click the bulb, and you will see 2 options:

1. Cast parameter to android.view.View.OnClickListener
2. Make 'YourActivity' implement 'android.view.View.OnClickListener'

The first option will change your code to `your_button.setOnClickListener((View.OnClickListener) this);`

The second option will add `implements View.OnClickListener`, and add onClick method:-

`@Override`
    `public void onClick(View v) {`

    `}`

I will focus more on the second option because I personally think it's way better in managing more than one button. Either one is fine but I will tell you later about it.

To go to other activity by clicking the button (YourActivity to NewActivity), all you need to do is add this code **in onClick method**:

`Intent intent = new Intent(this, NewActivity.class);`
`startActivity(intent);`

OR

`startActivity(new Intent(this, NewActivity.class));`