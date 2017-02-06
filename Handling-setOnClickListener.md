To move from an activity to another can be handled using onClickListener of a button. Make sure you already, in layman term, 'tell' the activity which button to use from it's layout by using findViewById.

For example,

    Button your_button = (Button) findViewById(R.id.your_button_id_in_layout);

You should 'tell' the activity the button, when clicked, what will happen. In this example, it will start another activity.

    your_button.setOnClickListener(this);

In Android Studio, **this** will have red jagged line. When you click it, a red bulb will appear at the leftmost of the code. Click the bulb, and you will see **2 options**:

1. Cast parameter to android.view.View.OnClickListener
2. Make 'YourActivity' implement 'android.view.View.OnClickListener'

The **first option** when you **choose** it will change your code to `your_button.setOnClickListener((View.OnClickListener) this);`

Meanwhile the **second option** will add `implements View.OnClickListener`, and add onClick method:-

    @Override  
        public void onClick(View v) {  
            // add your code here  
        }

You can only choose **either one**. I will focus more on the **second option** because I personally think it's way better in managing more than one button. Either one is fine but I will tell you later about it.

## How to use

To go to other activity by clicking the button (YourActivity **to** NewActivity), all you need to do is add this code **in onClick method**, (noticed the comment of **`// add your code here`** ? That's where you should put the Intent):

    Intent intent = new Intent(this, NewActivity.class);
    startActivity(intent);

OR

    startActivity(new Intent(this, NewActivity.class));

## How it will look?

After you followed the instructions above, you code should be like this:

    @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.your_activity_layout);
    
            Button your_button = (Button) findViewById(R.id.your_button_id_in_layout);
            your_button.setOnClickListener(this);
        }
    
    @Override
        public void onClick(View v) {
            // add your code here
            Intent intent = new Intent(this, NewActivity.class);
            startActivity(intent);
       }

That's all!

***

## One more way!

If you replace `this` in `setOnClickListener(this)` with `new On` (yes you read it right I didn't type in full), Android Studio will give suggestion of few things, including `OnClickListener`. Just choose it and you will get like below:

    your_button.setOnClickListener(new View.OnClickListener() {  
                @Override  
                public void onClick(View v) {  
                    // add your code here  
                }  
            });`

This one already have onClick method with it. Same rule applied to add startActivity like mentioned above - add it **in onClick**. Using this way, you don't need to tell the onClick method _which_ button will do _what_ (in case have more than one button).

So, in the end your code will look like this:

    @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.your_activity_layout);
    
            Button your_button = (Button) findViewById(R.id.your_button_id_in_layout);
            your_button.setOnClickListener(new View.OnClickListener() {  
                @Override  
                public void onClick(View v) {  
                    // add your code here  
                }  
            });`
        }