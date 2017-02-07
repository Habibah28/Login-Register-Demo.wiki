[Previously](https://github.com/Habibah28/Login-Register-Demo/wiki/Handling-setOnClickListener), the example is for one button. What about more than one? Clue: Conditional statement.

We must tell the app which button will do what. In this note, I will use switch case. If else is fine but switch case is way more organized. We start by declaring the button widgets in `onCreate`:

    Button button_one = (Button) findViewById(R.id.button_one_id_in_layout);
    Button button_two = (Button) findViewById(R.id.button_two_id_in_layout);

Both need their own setOnClickListener:

    button_one.setOnClickListener(this);
    button_two.setOnClickListener(this);

Keep in mind, for the next lines of codes is for `onClick` method! Refer to comments of each line for explanation

    @Override  
    public void onClick(View v) {  
        int id = v.getId(); // get the id of the buttons. Ids are an integer datatype.
    
        // I won't explain much of switch case as it is in the basic of Java knowledge
        switch(id) {
            case (R.id.button_one_id_in_layout): // 1.1 when user click the first button...
                // 1.2 what will happen? Maybe start an activity?
                break; // DO NOT FORGET THIS VERY IMPORTANT LINE OF CODE
    
            case (R.id.button_two_id_in_layout): // 2.1 if user click the second button...
                // 2.2 again, what will happen here?
                break;
        }
    }

If you have more buttons, just continue the `case`! Don't forget to declare the buttons in `onCreate`. Click [here](https://www.tutorialspoint.com/java/switch_statement_in_java.htm) to learn more of switch case.