## 1.命名规则：
①标识符命名规则：标识符必须由字母·下划线·美元符号﹩和数字0~9组成的字符序列表示，且不能以数字开头，不能有除此之外的其他字符，如空格符·%·+·&·#等。不能用关键字命名，但关键字可以作为名字的一部分。Java严格区分大小写。
②命名中的一些约定：包名：用小写英文单词表示，如java.applet;类名和接口名：通常是名词，用一个或几个英文单词表示，第一个字母和名字内的其他所有单词的第一个字母大写，如String.Graphics.Color等；方法名：通常是动词，第一个字母小写，如果有其他单词，则每个单词的第一个字母大写，如main().println().drawString().setColor()等；变量名或类的对象名：与方法的大小写规则一样；变量名：声明为public static final,字母全部用大写，单词与单词之间用下划线隔开，如PI.MAX_VALUE.MIN_VALUE等。
## 2.基本数据类型：
### 类型名称            关键字           占用位数
字节型               byte             8 ，                单精度浮点数               float                          32，
短整型               short            16，                双精度浮点数               double                         64，
整型                 int              32，                字符型                    char                           16，
长整型               Long             64，                布尔型                    boolean                              
## 3.方法定义形式：
                  [修饰词] 返回值类型  方法名称（[参数列表]）{
                  //方法体
                  }
### eg:下面的方法max实现的功能是求两个double数的最大值：
             double max(double x,double y){
                return x>y?x:y;
             }
###    下面的方法findSum实现的功能是求连续的自然数m~n的和：
             int findSum(int m,int n){
                  int sum=0;
                  for(int i=m;i<=n;i++){
                        sum+=i;
                  }
                  return sum;
             }
###    下面的方法show没有返回值，功能是在命令行输出两个整型参数的和：
             void show(int x,int y){
                   System.out.println(x+"+"+y+"="+(x+y));
             }