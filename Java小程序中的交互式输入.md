## Java应用程序中常使用System.out.println向屏幕输出，这里的System.out表示标准输出设备（如显示屏）。类似的，System.in则表示标准输入设备（如键盘）。
## 如果Java应用程序在运行过程中需要从键盘读入数据，可以如下实现。
## ⑴声明并创建缓冲字符输入流类BufferedReader的对象
     BufferedReader buf=new BufferedReader(new InputStreamReader(System.in));
  构造方法的参数System.in表示从键盘输入，通过这种方式声明和创建的buf对象可以把键盘输入的字符串读到缓冲区中。
## ⑵调用BufferedReader类的readLine()方法
     String str=buf.readLine();
   它没有参数，功能是：读取缓冲区中的一行字符串并返回。上面的语句实现了读取命令行输入的一行字符串并赋值给字符串变量str，以供程序中使用。
## ⑶处理输入输出的异常
   由于BufferedReader类及其方法readLine()方会抛出输入输出异常（IOException）.为了简便起见，在这里不处理异常，只在main()方法的方法头增加了throws IOException,把IOException异常抛出，交给Java虚拟机来处理。即：
     public static void main(String[] args)throws IOException
## ★★注：想要使用上述方法要在main方法前导入该程序要用到的java.io包中的3个类：IOException类，BufferedReader类，InputStreamReader类中的你所需要的。例如：
            import java.io.IOEception;
            import java.io.BufferedReader;
            import java.io.InputStreamReader;






