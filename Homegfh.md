Welcome to the IS wiki!
package triangulos;

/**
 *
 * @author T-201
 */
public class ProbarTriangulos {
    public static void main(String[] args) {
        
          Triangulos t1=new Triangulos();
    t1.setA();
       System.out.println("Ingresa el valor a: "getA());
               
               if (a == b && b == c){
                System.out.println("El Triangulo es Equilatero");
           else
           {
               if (a == b || a == c || b == c)
                    System.out.println("El Triangulo es Isoceles");
               else
               {
                   if (a!=b || a!=c || c!=b)
                        System.out.println("El Triangulo es Escaleno");
               }
                   }
               }}}


______________________________________

package triangulos;

/**
 *
 * @author T-201
 */
public class Triangulos {

        
           private int a=0;
           private int b=0;
           private int c=0;
           

    public int getA() {
        return a;
    }

    public void setA(int a) {
        this.a = a;
    }

    public int getB() {
        return b;
    }

    public void setB(int b) {
        this.b = b;
    }


    public int getC() {
        return c;
    }

    public void setC(int c) {
        this.c = c;
    }}