There's obviously a lot more to FTC than making a motor spin when you press the Dpad! Let's look at how to read the documentation, so you can figure out the syntax for anything and everything FIRST has to offer.

## A first look
You can find the documentation by searching up "FTC Javadoc" and clicking the first or second link. When you get there, you'll find something that looks like
![FTC Javadoc homepage](https://gyazo.com/c0e290ab3f67a82dbcfff34cb3b21bd8.png)

It's slightly intimidating. But if you're going to be a successful programmer, you'll need to read documentation like a pro, so let me show you a few pointers.

## Example: trigger pull
Let's solve an example problem:
```java
if( /* right trigger pulled */) {

}
```
Ugh! I just don't know what to put! How do you even read the triggers? Let's see if Javadoc can help us.

### Finding a class
See that sidebar labeled "All Classes"? It is pretty much just what it says it is: a list of every class. If you know the exact class you need, great! We don't, so let's scroll until we spot something that can help us:

![Scrolling to Gamepad](https://gyazo.com/6e7c5b2b092de2ce46ceaf63c02ebe25.gif)

The Gamepad class seems to be promising. Let's click on it and have a look:

### Class info
![Description of Gamepad class](https://gyazo.com/05949afcbc3494700dff094ab1be28fb.png)

Okay. That looks like some info written by the people at FIRST, and it seems rather helpful. It tells us that triggers are floats, and are 0 when they aren't being pulled. Let's keep scrolling...

### Field Summary
We'll eventually land on a section called *Field Summary* in clear italic text, and it's starting to list some buttons and such. Ooh, look!
![Right trigger](https://gyazo.com/ce0eccb99d19b418c78e71fca63fcc70.png)

This tells us that we the Gamepad class has a field called `right_trigger` which is a float.

### Types
So we can just...
```java
if(gamepad1.right_trigger) { // THIS IS WRONG
```
Not quite. Remember, it says that the trigger value is a float, not a boolean. You can't just ask whether a number is true or not, that doesn't make any sense! So let's change our code:
```java
if(gamepad1.right_trigger > 0.5) {
```
There we go. By comparing the trigger value to 0.5, we have a complete boolean statement that can be either true or false - we're checking if the trigger is being pulled at 0.5 or harder. Problem solved!