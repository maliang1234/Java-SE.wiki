## 1. 计算程序运行的时间
### 如果求两件事件的时间差，可以使用java.lang包中Syatem类的以下方法：
### public static long currentTimeMillis()该方法的到自1970年1月1日0时0分0秒开始到当前的时间差值，单位为毫秒。
### eg:                  
                          public class 计算时间的方法 {
	                  public static void main(String[] args) {
		              long t1=System.currentTimeMillis(),t2;
		              for(int i=0;i<10000000;i++)
			          System.out.print("");
		                  t2=System.currentTimeMillis();
		                  System.out.println((t2-t1)/1000.0+"秒");
	                       }
                        }
## 2.应用程序启动其他程序的运行
### 使用java.lang包中的Runting类和Process类可以在应用程序中启动其他程序的执行。
### eg:                       
                           import java.io.IOException;
                           public class RunProgram {
                                        //用这个程序启动扑克牌游戏game.exe
	                       public static void main(String[] args)throws IOException {
		                    String prog="game\\card.exe";
		                    Process p1=Runtime.getRuntime().exec(prog);
		                    for(int i=0;i<50000000;i++)
			                System.out.print("");
		                        p1.destroy();
	                            }
                                }