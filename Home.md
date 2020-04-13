## Preliminaries

The following are constants and methods [were created in ResultAnalyzer.analyze()](https://github.com/Baltasarq/CorvarJar/blob/master/src/com/devbaltasarq/corvarjar/ResultAnalyzer.java).

- a1, a2 and a3, all 1 at this stage. These are reserved for future use in case we need to give more weight to one of the factors.

- `DEFAULT_SDn = average SDNN`, taken as 50 m.

- `DEFAULT_rMSn = average rMSSD`, taken as 40 ms.

- `DEFAULT_BPMn = average beats per minute`, taken as 60 bpm.

The next methods were created to allows the calculation of the stress level.

```java
   /** Main analysis method */
   public void analyze();

    /** Calculates the stress level, resulting in a value 
      * between -1 (or less) and 1 (or more). */
   private void calculateStress();

    /**
     * Returns the calculated stress
     * 0 or less (negative) : no stress at all.
     * 1 or more: (positive): absolute stress.
     * an intermediate value 0-1, e.g. 0.43 some stress.
     * @return a value between 0 (or less) (no stress at all)
     *         to 1 or more (very stressed).
     */
    public float getStressLevel();

    /** @return the normal standard deviation. */
    public float getSTDn();

    /** @return the normal RMS. */
    public float getRMSn();

    /** @return the normal mean bpm. */
    public float getMeanBPMn();

    /** Sets a new normal standard deviation.
      * @param v the new value.
      */
    public void setSTDn(float v);

    /** Sets a new normal RMS.
     * @param v the new value.
     */
    public void setRMSn(float v);

    /** Sets a new normal bpm.
     * @param v the new value.
     */
    public void setMeanBPMn(float v);
```

## How to calculate the stress level

Once an instance of **ResultAnalyzer**, has been created, just call **ResultAnalyzer**.*analyze()* and then **ResultAnalyzer**.*getStressLevel()*. 

*Optional*: before calling **ResultAnalyzer**.*analyze()*, you can set the levels of the *STDn*, *rMSn* and *BPMn*. For example, the mean beats por minute call be set with **ResultAnalyzer**.*setMeanBPMn( f )*.

```java
ResultAnalyzer analyzer = new ResultAnalyzer( "result_data.json" );

analyzer.setMeanBPMn( 80.0f );
analyzer.analyze();
float stressLevel = analyzer.getStressLevel();
```

