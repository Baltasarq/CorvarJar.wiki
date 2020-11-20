## Preliminaries

The following are constants and methods [were created in ResultAnalyzer.analyze()](https://github.com/Baltasarq/CorvarJar/blob/master/src/com/devbaltasarq/corvarjar/ResultAnalyzer.java).

The next methods were created to allow the calculation of the stress level.

```java
   /** Main analysis method */
   public void analyze();

    /** Calculates the stress level, resulting in a value 
      * between -1 (or less) and 1 (or more). */
   private void calculateStress();

   /** @return the calculated stress index. */
   public float getStressLevel();

   /** @return the median of RR (MADRR value), in ms. */
   public float getMadRR();

   /** @return the entropy. */
   public float getApEn();

   /** @return a value between 0 and 1. Values > .5 indicate stress. */
   public float getProbeStress();
```

## How to calculate the stress level

Once an instance of **ResultAnalyzer**, has been created, just call **ResultAnalyzer**.*analyze()* and then **ResultAnalyzer**.*getStressLevel()* or **ResultAnalyzer**.*getProbeStress()*.

```java
ResultAnalyzer analyzer = new ResultAnalyzer( "result_data.json" );

analyzer.analyze();
float stressLevel = analyzer.getProbeStress();
```

Values obtained from **ResultAnalyzer**.*getProbeStress()* are in a range of 0..1. A value greater than 0.5 indicates stress.
