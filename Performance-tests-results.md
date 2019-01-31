
## Tested hardware & OS

| Make  | CPU model | Hz   | uArch    | Core        | #Cores | #Threads | OS      |
|-------|-----------|------|----------|-------------|-------:|---------:|---------|
| Intel | i7-6770HQ | 2600 | Skylake  | Skylake-H   |      4 |        8 | Linux   |
| Intel | i7-4810MQ | 2800 | Haswell  | Haswell     |      4 |        8 | Linux   |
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

| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |        247.4 |  213.0 |  191.0 |
| A4-5000   | x86     |        251.4 |  221.4 |  206.6 |
| i5-580M   | x64     |        169.6 |  130.3 |  130.6 |
| i5-580M   | x86     |        199.3 |  137.3 |  130.2 |
| i7-6770HQ | x64     |              |   88.7 |   84.7 |
| i7-6770HQ | x86     |              |        |   87.0 |

Results are given in seconds.

#### Percent difference to previous version
| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |         Base | -13.9% | -10.3% |
| A4-5000   | x86     |         Base | -12.0% |  -6.7% |
| i5-580M   | x64     |     Base     | -23.2% |   0.3% |
| i5-580M   | x86     |     Base     | -31.1% |  -5.2% |
| i7-6770HQ | x64     |              |   Base |  -4.4% |

A negative value means improvement.

### "Single thread" test results

In this test only single enigma process runs at the time.

| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |        245.9 |  212.1 |  190.3 |
| A4-5000   | x86     |        250.0 |  220.4 |  205.9 |
| i5-580M   | x64     |         91.9 |   75.7 |   76.2 |
| i5-580M   | x86     |        107.2 |   78.2 |   77.4 |
| i7-6770HQ | x64     |              |   55.3 |   54.2 |
| i7-6770HQ | x86     |              |        |   56.2 |

Results are given in seconds.

#### Percent difference to previous version
| CPU model | bitness | Enigma3 1.05 | v1.1.0 | v1.1.1 |
|-----------|---------|-------------:|-------:|-------:|
| A4-5000   | x64     |         Base | -13.7% | -10.3% |
| A4-5000   | x86     |         Base | -11.9% |  -6.6% |
| i5-580M   | x64     |         Base | -17.6% |   0.6% |
| i5-580M   | x86     |         Base | -27.0% |  -1.1% |
| i7-6770HQ | x64     |              |   Base |  -2.0% |

A negative value means improvement.