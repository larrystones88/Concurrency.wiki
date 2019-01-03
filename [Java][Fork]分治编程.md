1.使用RecursiveAction分解任务
import java.util.concurrent.ForkJoinPool;

/**
 *
 * @author leilei
 */
public class ForkJoinTest{

    /**
     * @param args the command line arguments
     */
    public static void main(String[] args) throws InterruptedException{
        // TODO code application logic here
        ForkJoinPool pool = new ForkJoinPool();
        pool.submit(new MyRecursiveAction(1,10));
        Thread.sleep(5000);
    }
    
}

import java.util.concurrent.RecursiveAction;
/**
 *
 * @author leilei
 */
public class MyRecursiveAction {
    private int beginValue;
    private int endValue;
    
    public MyRecursiveAction(int beginValue,int endValue)
    {
        super();
        this.beginValue = beginValue;
        this.endValue = endValue;
    }
    
    protected void compute(){
        System.out.println(Thread.currentThread().getName()+"------");
        if(endValue - beginValue > 2){
                int midNum = (beginValue+endValue)/2;
                MyRecursiveAction leftAction = new MyRecursiveAction(beginValue,midNum);
                MyRecursiveAction rightAction = new MyRecursiveAction(midNum+1,endValue);
                this.invokeAll(leftAction,rightAction);
        }
        else
        {
                System.out.println("combination:"+beginValue+"-"+"endValue");
        }
    }

}