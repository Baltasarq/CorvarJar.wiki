## Preliminaries

The following are fixed parameters:

- a1, a2 and a3, all 1 at this stage. These are reserved for future use in case we need to give more weight to one of the factors.

- `SDn = SDNN normal`, taken as 50 m.

- `rMSn = rMSSD normal`, taken as 40 ms.

- `FCn = frecuencia cardíaca normal`, taken as 60 bpm.

The following constants were [created in ResultAnalyzer.analyze()](https://github.com/Baltasarq/CorvarJar/blob/efbd24b8380bf9a2dae531ea9d553a17494c291b/src/com/devbaltasarq/corvarjar/ResultAnalyzer.java#L23):

```java
    // Stress level calculation constants
    private static float STRESS_LEVEL_A1 = 1.0f;
    private static float STRESS_LEVEL_A2 = 1.0f;
    private static float STRESS_LEVEL_A3 = 1.0f;
    private static float STDn = 50.0f;          // ms
    private static float RMSn = 40.0f;          // ms
    private static float FCn = 60.0f;           // bpm
```

The calculation for the main values (in [ResultAnalyzer.analyze()](https://github.com/Baltasarq/CorvarJar/blob/efbd24b8380bf9a2dae531ea9d553a17494c291b/src/com/devbaltasarq/corvarjar/ResultAnalyzer.java#L82)):

```java
    public void analyze()
    {
        // more stuff...

        // Calculate stress level
       this.valueRMS = this.calculateRMSSD( this.dataRR );
       this.valueSTD = this.calculateSTD( this.dataRR );
       this.valueMeanFC = this.calculateMean( this.dataRR );
       this.calculateStress();

        // more stuff...
    }
```

## New functions

The following functions were created in **ResultAnalyzer** ([ResultAnalyzer](https://github.com/Baltasarq/CorvarJar/blob/efbd24b8380bf9a2dae531ea9d553a17494c291b/src/com/devbaltasarq/corvarjar/ResultAnalyzer.java#L618)):

```java
    /** Calculates the stress level, resulting in a value between -1 and 1. */
    private void calculateStress()
    {
        this.stress = 0.33f * (
                    STRESS_LEVEL_A1 * ( ( STDn - this.valueSTD ) / STDn )
                    + STRESS_LEVEL_A2 * ( ( RMSn - this.valueRMS ) / RMSn )
                    + STRESS_LEVEL_A3 * ( ( FCn - this.valueMeanFC ) / FCn ) );
    }

    /**
     * Returns the calculated stress
     * 0 or less (negative) : no stress at all.
     * 1 or more: (positive): absolute stress.
     * an intermediate value 0-1, e.g. 0.43 some stress.
     * @return a value between 0 (or less) (no stress at all)
     *         to 1 or more (very stressed).
     */
    public float getStressLevel() { return this.stress; }
```

## How to calculate the stress level

Once an instance of **ResultAnalyzer**, has been created, just call **ResultAnalyzer**.*analyze()* and then **ResultAnalyzer**.*getStressLevel()*:

```java
ResultAnalyzer analyzer = new ResultAnalyzer( "result_data.json" );

analyzer.analyze();
float stressLevel = analyzer.getStressLevel();
```

