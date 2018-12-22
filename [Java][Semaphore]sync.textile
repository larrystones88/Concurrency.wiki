1. Create 3 threads and PV operation in the thread

package concurrent;

import java.util.concurrent.Semaphore;

/**
 *
 * @author uid22573
 */
public class Service {
    private Semaphore sem = new Semaphore(1);
    public void testMethod(){
        try{
            sem.acquire();
            System.out.println(Thread.currentThread().getName()
            + "begin timer=" + System.currentTimeMillis());
            Thread.sleep(5000);
            System.out.println(Thread.currentThread().getName() 
            + "end timer="+System.currentTimeMillis());
            sem.release();
        }
        catch(Exception e){
            e.printStackTrace();
        }
    }
}
======Threads A B C======
package concurrent;

/**
 *
 * @author uid22573
 */
public class ThreadA extends Thread{
    private Service serv;
    
    public ThreadA(Service serv){
        super();
        this.serv = serv;
    }
    
    public void run(){
        serv.testMethod();
    }
}

package concurrent;

/**
 *
 * @author uid22573
 */
public class ThreadB extends Thread{
    private Service serv;
    
    public ThreadB(Service serv){
        super();
        this.serv = serv;
    }
    
    public void run(){
        serv.testMethod();
    }
}

package concurrent;

/**
 *
 * @author uid22573
 */
public class ThreadC extends Thread{
    private Service serv;
    
    public ThreadC(Service serv){
        super();
        this.serv = serv;
    }
    
    public void run(){
        serv.testMethod();
    }
}

