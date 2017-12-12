# JAVA SE
## 1.java小程序中界面的一些要点：
### java小程序中的输出结果换行时只能通过修改drawstring方法的输出位置坐标来实现。要用该方法import语句引入，例如：
      import java.awt.*;//或者import java.awt.Graphiccs;
      import java.applet.*;//或者import java.applet.Applet;

      public class output extends Applet{
         public void paint(Graphics g){
            int xPos=20,yPos=20;//第一行输出时的开始坐标
            int k=0;//控制换行的整型变量
            for(int i=1;i<=30;i++,k++){
                  g.drawString("i="+i,xPos,yPos);//输出i的值
                  xPos+=35;本行的下一个输出位置的x坐标增加35像素
                  if((k+1)%10==0){//换行
                       xPos=20; //与第一行对齐
                       yPos+=20;//下一行y坐标增加行间距20
                   }
                }
            }
        } 
