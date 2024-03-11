                                   # what is constructor overloading?
Ans-

- Constructor overloading refers to defining multiple constructors within a class with different parameter lists for creating different objects with various initializations.

- Whereas, there is no such thing as constructor overriding in Java because constructors cannot be overridden; only methods can.
- Rules
- Constructor name must be the same as its class name
- A Constructor must have no explicit return type
- A Java constructor cannot be abstract, static, final, and synchronized

                                   #why we use constructor overloading?
Ans-
- The purpose of constructor overloading is to provide different ways to initialize an object of a class.

- The purpose of method overloading is to provide different ways to perform a specific action in a class. 
- Constructors do not have a return type.

Example-


class Student5{  
    int id;  
    String name;  
    int age;  
    
    Student5(int i,String n){  
    id = i;  
    name = n;  
    }  
   
    Student5(int i,String n,int a){  
    id = i;  
    name = n;  
    age=a;  
    }  
    void display(){System.out.println(id+" "+name+" "+age);}  
   
    public static void main(String args[]){  
    Student5 s1 = new Student5(111,"Karan");  
    Student5 s2 = new Student5(222,"Aryan",25);  
    s1.display();  
    s2.display();  
   }  
}  

Output-
111 Karan 0
222 Aryan 25