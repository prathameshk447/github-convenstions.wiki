                                              # - String Buffer
String Buffer-
- String Buffer is synchronized i.e. thread safe. It means two threads can't call the methods of StringBuffer simultaneously.
- String Buffer is less efficient than StringBuilder.
- String Buffer was introduced in Java 1.0
- Example-
public class BufferTest{  
    public static void main(String[] args){  
        StringBuffer buffer=new StringBuffer("hello");  
        buffer.append("java");  
        System.out.println(buffer);  
    }  
}  

                                           # - String Builder
String Builder-
- StringBuilder is non-synchronized i.e. not thread safe. It means two threads can call the methods of StringBuilder simultaneously.
- StringBuilder is more efficient than String Buffer.
- StringBuilder was introduced in Java 1.5
- Example-
public class BuilderTest{  
    public static void main(String[] args){  
        StringBuilder builder=new StringBuilder("hello");  
        builder.append("java");  
        System.out.println(builder);  
    }  
}  