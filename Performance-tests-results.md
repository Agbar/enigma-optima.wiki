
## Tested hardware & OS

| Make  | CPU model | Hz   | uArch    | Core        | #Cores | #Threads | OS      |
|-------|-----------|------|----------|-------------|-------:|---------:|---------|
| Intel | i7-6770HQ | 2600 | Skylake  | Skylake-H   |      4 |        8 | Linux   |
| Intel | i7-4810MQ | 2793 | Haswell  | Haswell     |      4 |        8 | Linux   |
| Intel | i5-580M   | 2645 | Westmere | Arrandale   | 2      | 4        | Windows |
| AMD   | A4-5000   | 1497 | Jaguar   | Kabini      | 4      | 4        | Windows |
| Intel | T4300     | 2095 | Core     | Penryn-3m   | 2      | 2        | Linux   |
| Intel | N270      | 1600 | Bonnell  | Dimondville | 1      | 2        | Linux   |
| Intel | U7600     | 1200 | Core     | Merom       | 2      | 2        | Linux   |

For every test processor was configured to use Performance governor (power plan on Windows). Turbo Boost was disabled if applicable.

## Results

Tables below show CPU time measured (in contrast to wall-clock time). It is a sum of system and user time.

### "All threads" test results

In this test one enigma process is created for every processor thread. Most importantly it exercises Hyper Threading performance.

#### Percent difference to previous version
| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |         Base | -13.9% | -10.3% |
| A4-5000   | x86     |         Base | -12.0% |  -6.7% |
| T4300     | x64     |              | Base   |   2.9% |
| i5-580M   | x64     |     Base     | -23.2% |   0.3% |
| i5-580M   | x86     |     Base     | -31.1% |  -5.2% |
| i7-6770HQ | x64     |              |   Base |  -4.4% |
| i7-4810MQ | x64     |              |   Base |  -2.1% |

A negative value means improvement.

#### Measured CPU times

| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |        247.4 |  213.0 |  191.0 |
| A4-5000   | x86     |        251.4 |  221.4 |  206.6 |
| T4300     | x64     |              |  139.3 |  143.4 |
| T4300     | x86     |              |        |  146.6 |
| i5-580M   | x64     |        169.6 |  130.3 |  130.6 |
| i5-580M   | x86     |        199.3 |  137.3 |  130.2 |
| i7-4810MQ | x64     |              |   88.0 |   86.1 |
| i7-4810MQ | x86     |              |        |   89.0 |
| i7-6770HQ | x64     |              |   88.7 |   84.7 |
| i7-6770HQ | x86     |              |        |   87.0 |

Results are given in seconds.

#### Normalized to 1 GHz

| uArch    | Core      | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|----------|-----------|---------|-------------:|-------:|-------:|
| Jaguar   | Kabini    | x64     |        370.3 |  318.8 |  286.0 |
| Jaguar   | Kabini    | x86     |        376.4 |  331.4 |  309.3 |
| Core     | Penryn-3m | x64     |              |  291.9 |  300.4 |
| Core     | Penryn-3m | x86     |              |        |  307.2 |
| Westmere | Arrandale | x64     |        448.7 |  344.5 |  345.5 |
| Westmere | Arrandale | x86     |        527.2 |  363.2 |  344.3 |
| Haswell  | Haswell   | x64     |              |  245.8 |  240.5 |
| Haswell  | Haswell   | x86     |              |        |  248.7 |
| Skylake  | Skylake-H | x64     |              |  230.5 |  220.3 |
| Skylake  | Skylake-H | x86     |              |        |  226.1 |


### "Single thread" test results

In this test only single enigma process runs at the time.

#### Percent difference to previous version
| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |         Base | -13.7% | -10.3% |
| A4-5000   | x86     |         Base | -11.9% |  -6.6% |
| T4300     | x64     |              |   Base |   0.4% |
| i5-580M   | x64     |         Base | -17.6% |   0.6% |
| i5-580M   | x86     |         Base | -27.0% |  -1.1% |
| i7-4810MQ | x64     |              |   Base |   1.3% |
| i7-6770HQ | x64     |              |   Base |  -2.0% |

A negative value means improvement.

#### Measured CPU times

| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |        245.9 |  212.1 |  190.3 |
| A4-5000   | x86     |        250.0 |  220.4 |  205.9 |
| T4300     | x64     |              |  105.9 |  106.3 |
| T4300     | x86     |              |        |  101.9 |
| i5-580M   | x64     |         91.9 |   75.7 |   76.2 |
| i5-580M   | x86     |        107.2 |   78.2 |   77.4 |
| i7-4810MQ | x64     |              |   52.0 |   52.7 |
| i7-4810MQ | x86     |              |        |   55.2 |
| i7-6770HQ | x64     |              |   55.3 |   54.2 |
| i7-6770HQ | x86     |              |        |   56.2 |

Results are given in seconds.



#### Normalized to 1 GHz

| uArch    | Core      | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|----------|-----------|---------|-------------:|-------:|-------:|
| Jaguar   | Kabini    | x64     |        368.0 |  317.5 |  284.9 |
| Jaguar   | Kabini    | x86     |        374.3 |  329.9 |  308.3 |
| Core     | Penryn-3m | x64     |              |  221.8 |  222.7 |
| Core     | Penryn-3m | x86     |              |        |  213.5 |
| Westmere | Arrandale | x64     |        242.9 |  200.2 |  201.4 |
| Westmere | Arrandale | x86     |        283.5 |  206.9 |  204.7 |
| Haswell  | Haswell   | x64     |              |  145.2 |  147.1 |
| Haswell  | Haswell   | x86     |              |        |  154.2 |
| Skylake  | Skylake-H | x64     |              |  143.8 |  141.0 |
| Skylake  | Skylake-H | x86     |              |        |  146.1 |
