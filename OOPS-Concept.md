                                             i)Anonymous Inner Class

**Anonymous Inner class:**

A class without name is called Anonymous inner class. In a special case, Functional Interfaces(Only 1 Abstract Method) can be implemented using anonymous inner class.

Example:

>           Runnable r =new Runnable(){
>               @Override
>               public void run(){
>                  System.out.println("Inside Run");
>               }
>           };
>            

Here Runnable is a Functional Interface(with only run() method).So instead of writing a separate implementation class,we can use anonymous class inorder to implement it.

|Wrong|Right|
|-|-|
|Runnable r=new Runnable();| Runnable r=new Runnable()<br>{<br>};|
|Its wrong because we are trying to create an object for interface|i)Here new Runnable(){} refers to implementation class of Runnable<br>ii)The implementation class is anonymous here,so it doesn't have any name. |
