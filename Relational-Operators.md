* We can apply Relational Operators for every primitive type except Boolean.

***
![Relational Operators](https://github.com/iracarus/JavaNotes/blob/master/Images/Screenshot%202019-07-16%2012.48.03.png)

[Relational Operators](https://gist.github.com/iracarus/2fd3f6ca613286dc3b628dd34289d3c7)
> @Test
    public void relationalOperators()
    {
        System.out.println( 10 < 20 ); // true
        System.out.println('a' < 10 ); // false
        System.out.println('a' < 97.6); // true
        System.out.println('a' < 'A'); // true
        //System.out.println( true > false); Error:(41, 34) java: bad operand types for binary operator '>'
                                          // first type:  boolean
                                          // second type: boolean
    } 
``