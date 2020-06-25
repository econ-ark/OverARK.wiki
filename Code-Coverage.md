Updated 2020-06-25

### "Key features" coverage

Key features taken from [here](https://github.com/econ-ark/OverARK/issues/18) as.

| Module	|statements	|missing	|excluded	|coverage |
| ------------- |:-------------:| -----:|-----:|-----:|
| HARK.utilities  |  361	| 195| 	0	| 46%| 
| HARK.core |  428| 	239	| 0| 	44%| 
| HARK.interpolation|  1548| 	1189| 	0| 	23%| 
| HARK.estimation |  51| 	51| 	0	| 0%| 
| HARK.simulation | 84	| 72	| 0	| 14%| 


### Full coverage.py report

| Module                                                                                                    | statements | missing | excluded | coverage |
|-----------------------------------------------------------------------------------------------------------|------------|---------|----------|----------|
| Total                                                                                                     | 139960     | 101218  | 172      | 28%      |
| HARK/ConsumptionSaving/ConsAggShockModel\.py                                                              | 660        | 86      | 0        | 87%      |
| HARK/ConsumptionSaving/ConsGenIncProcessModel\.py                                                         | 357        | 43      | 0        | 88%      |
| HARK/ConsumptionSaving/ConsIndShockModel\.py                                                              | 808        | 131     | 0        | 84%      |
| HARK/ConsumptionSaving/ConsMarkovModel\.py                                                                | 337        | 48      | 0        | 86%      |
| HARK/ConsumptionSaving/ConsMedModel\.py                                                                   | 434        | 116     | 0        | 73%      |
| HARK/ConsumptionSaving/ConsPortfolioModel\.py                                                             | 391        | 164     | 0        | 58%      |
| HARK/ConsumptionSaving/ConsPrefShockModel\.py                                                             | 126        | 26      | 0        | 79%      |
| HARK/ConsumptionSaving/ConsRepAgentModel\.py                                                              | 127        | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/TractableBufferStockModel\.py                                                      | 145        | 24      | 0        | 83%      |
| HARK/ConsumptionSaving/\_\_init\_\_\.py                                                                   | 0          | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/\_\_init\_\_\.py                                                             | 0          | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsAggShockModel\.py                                                  | 48         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsGenIncProcessModel\.py                                             | 30         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsMarkovModel\.py                                                    | 55         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsMedModel\.py                                                       | 14         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsPortfolioModel\.py                                                 | 10         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsPrefShockModel\.py                                                 | 40         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_ConsRepAgentModel\.py                                                  | 26         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_IndShockConsumerType\.py                                               | 133        | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_KinkedRconsumerType\.py                                                | 15         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_PerfForesightConsumerType\.py                                          | 42         | 0       | 0        | 100%     |
| HARK/ConsumptionSaving/tests/test\_modelInits\.py                                                         | 43         | 8       | 0        | 81%      |
| HARK/ConsumptionSaving/tests/test\_modelcomparisons\.py                                                   | 60         | 1       | 0        | 98%      |
| HARK/\_\_init\_\_\.py                                                                                     | 18         | 5       | 0        | 72%      |
| HARK/core\.py                                                                                             | 375        | 36      | 0        | 90%      |
| HARK/datasets/\_\_init\_\_\.py                                                                            | 1          | 0       | 0        | 100%     |
| HARK/datasets/load\_data\.py                                                                              | 15         | 0       | 0        | 100%     |
| HARK/datasets/tests/test\_load\_data\.py                                                                  | 8          | 0       | 0        | 100%     |
| HARK/dcegm\.py                                                                                            | 58         | 0       | 0        | 100%     |
| HARK/distribution\.py                                                                                     | 284        | 77      | 0        | 73%      |
| HARK/interpolation\.py                                                                                    | 1573       | 948     | 0        | 40%      |
| HARK/parallel\.py                                                                                         | 20         | 0       | 0        | 100%     |
| HARK/simulation\.py                                                                                       | 3          | 0       | 0        | 100%     |
| HARK/tests/\_\_init\_\_\.py                                                                               | 0          | 0       | 0        | 100%     |
| HARK/tests/test\_HARKutilities\.py                                                                        | 24         | 0       | 0        | 100%     |
| HARK/tests/test\_TractableBufferStockModel\.py                                                            | 16         | 1       | 0        | 94%      |
| HARK/tests/test\_approxDstns\.py                                                                          | 17         | 0       | 0        | 100%     |
| HARK/tests/test\_core\.py                                                                                 | 56         | 0       | 0        | 100%     |
| HARK/tests/test\_dcegm\.py                                                                                | 21         | 0       | 0        | 100%     |
| HARK/tests/test\_discrete\.py                                                                             | 45         | 0       | 0        | 100%     |
| HARK/tests/test\_distribution\.py                                                                         | 19         | 0       | 0        | 100%     |
| HARK/tests/test\_interpolation\.py                                                                        | 101        | 0       | 0        | 100%     |
| HARK/tests/test\_parallel\.py                                                                             | 16         | 0       | 0        | 100%     |
| HARK/tests/test\_simulate\.py                                                                             | 12         | 0       | 0        | 100%     |
| HARK/tests/test\_simulation\.py                                                                           | 2          | 0       | 0        | 100%     |
| HARK/tests/test\_validators\.py                                                                           | 26         | 9       | 0        | 65%      |
| HARK/utilities\.py                                                                                        | 270        | 182     | 0        | 33%      |
| HARK/validators\.py                                                                                       | 13         | 0       | 0        | 100%     |