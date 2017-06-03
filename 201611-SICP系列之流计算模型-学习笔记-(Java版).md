# 1 Outline
用Java语言写了如下程序：
* PiEstimator：用Cesaro方法估算PI值。
* Procedures：未用Stream实现的sumOddsSquare和oddFibs。
* ProceduresWithJava8Stream：用Java 8 Stream实现的sumOddsSquare和oddFibs。

# 2 PiEstimator
```java
import java.util.function.BooleanSupplier;
import java.util.stream.DoubleStream;
import java.util.stream.IntStream;

public class PiEstimator
{
    private static final int MAX_RANDOM_NUMER = 100000;
    
    public static double estimate(int count)
    {
        return Math.sqrt(6 / monteCarlo(count, cesaro()));
    }

    private static double monteCarlo(int count, BooleanSupplier cesaro)
    {
        long trueCount = IntStream.range(1, count + 1)
                                  .mapToObj((c) -> cesaro.getAsBoolean())
                                  .filter((b) -> b)
                                  .count();
        return 1.0 * trueCount / count;
    }

    private static BooleanSupplier cesaro()
    {
        return () -> {
            return gcd(randomNumber(), randomNumber()) == 1;
        };
    }

    private static int randomNumber()
    {
        return (int)(Math.random() * MAX_RANDOM_NUMER) + 1;
    }
    
    private static int gcd(int x, int y)
    {
        if(y == 0)
        {
            return x;
        }
        
        return gcd(y, x % y);
    }
    
    private static DoubleStream estimate(int...counts)
    {
        return IntStream.of(counts).mapToDouble((count) -> estimate(count));
    }
    
    public static void main(String[] args)
    {
        DoubleStream pis = PiEstimator.estimate(1000, 10000, 100000, 1000000, 10000000);
        pis.forEach((pi) -> System.out.println(pi));
    }
}
```

# 3 Procedures
**ProceduresTest.java**
```java
import static fayelab.sicp.stream.t201706.Procedures.*;
import static java.util.Arrays.asList;

import junit.framework.TestCase;

public class ProceduresTest extends TestCase
{
    public void test_sumOddsSquare()
    {
        BiTuple<?, ?> biTree = biTuple(biTuple(1, biTuple(2, 7)), biTuple(19, biTuple(12, 14)));
        assertEquals(411, sumOddsSquare(biTree));
    }
    
    public void test_oddFibs()
    {
        assertEquals(asList(1, 2, 4, 5), oddFibs(6));
    }
}
```

**Procedures.java**
```java
import java.util.ArrayList;
import java.util.List;

public class Procedures
{
    public static int sumOddsSquare(Object obj)
    {
        if(obj instanceof BiTuple<?, ?>)
        {
            return sumOddsSquareForBiTuple((BiTuple<?, ?>)obj);
        }
        
        return sumOddsSquareForInteger((Integer)obj);
    }

    private static int sumOddsSquareForBiTuple(BiTuple<?, ?> biTuple)
    {
        return sumOddsSquare(biTuple.getElement1()) + sumOddsSquare(biTuple.getElement2());
    }

    private static int sumOddsSquareForInteger(Integer integer)
    {
        int n = integer.intValue();
        
        if(isOdd(n))
        {
            return square(n);
        }
        
        return 0;
    }
    
    public static List<Integer> oddFibs(int n)
    {
        List<Integer> result = new ArrayList<>();
        
        for(int i = 0; i <= n; i++)
        {
            if(isOdd(fib(i)))
            {
                result.add(i);
            }
        }
        
        return result;
    }

    private static boolean isOdd(int n)
    {
        return n % 2 == 1;
    }
    
    private static int square(int n)
    {
        return n * n;
    }
    
    private static int fib(int n)
    {
        int a = 0;
        int b = 1;
        int s = 0;
        
        if(n == 0)
        {
            return a;
        }
        
        if(n == 1)
        {
            return b;
        }
        
        for(int i = 0; i <= n - 2; i++)
        {
            s = a + b;
            a = b;
            b = s;
        }
        
        return s;
    }

    public static <E1, E2> BiTuple<E1, E2> biTuple(E1 element1, E2 element2)
    {
        return new BiTuple<>(element1, element2);
    }
    
    static class BiTuple<E1, E2>
    {
        private E1 element1;
        private E2 element2;
        
        public BiTuple(E1 element1, E2 element2)
        {
            this.element1 = element1;
            this.element2 = element2;
        }
    
        public E1 getElement1()
        {
            return element1;
        }
    
        public E2 getElement2()
        {
            return element2;
        }
    }
}
```


