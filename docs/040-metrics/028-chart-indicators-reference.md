# Chart indicators reference

Generated from the node's list of chart indicators.

Every row is an indicator you can name in a [chart metric](027-chart-metrics.md). The indicator column is what you write in `"indicator"`. The settings column lists each setting with its default and the range a profile may give it in `"params"`, and a setting marked whole takes whole numbers only. The candles column is how many candles of the chosen length the indicator needs before it gives a value at its default settings, and changing a setting changes that count. The volume column says whether the indicator reads the volume of a candle, which is the pair's trading volume over the last 24 hours as it stood at that candle.

Every indicator gives the output `value`, and `mesaAdaptiveMovingAverage` also gives `fama`, the slower line that follows it. A pattern gives 1 where it appears and 0 where it does not, and a few give -1 for the bearish form of a pattern.

`hullMovingAverage` and `exponentialHullMovingAverage` take their two inner lengths from `period`, as the Hull method does: half of it, and its square root, both rounded down.

Most indicators work on any candle length. A few read the length itself:

- `historicalVolatility`, `parkinsonVolatility` and `rollingSharpeRatio` scale their value to a year of the candles they read.
- `previousDayHighAndLow` and the pivot indicators (`camarillaPivotPoints`, `centralPivotRange`, `demarkPivotPoints`, `fibonacciPivotPoints`, `woodiePivotPoints`) read the previous UTC day. They work on candles of one day or shorter, once the whole previous day is in the history, so on `1m` candles, which the platform keeps for 8 hours, they give no value.
- `dualThrust`, `openingRangeBreakout`, `rBreaker` and `volatilityBreakout` group the candles into UTC days, so they too work on candles of one day or shorter.
- `tripleScreenTradingSystem` joins three 4 hour candles into each 12 hour bar, so it gives a value on `4h` candles only.

## Trend

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `accumulativeSwingIndex` | Accumulative Swing Index | limitWindow 100 (1 to 500, whole) | 3 | no |
| `adaptiveLaguerreFilter` | Adaptive Laguerre Filter | window 20 (1 to 500, whole); gammaWindow 5 (1 to 500, whole) | 60 | no |
| `ahrensMovingAverage` | Ahrens Moving Average | period 9 (2 to 500, whole) | 40 | no |
| `alphatrend` | AlphaTrend | atrPeriod 14 (1 to 500, whole); rsiPeriod 14 (2 to 500, whole); coefficient 1 (0.1 to 10) | 30 | no |
| `arnaudLegouxMovingAverage` | Arnaud Legoux Moving Average | window 9 (2 to 500, whole); offset 0.85 (0.1 to 1); sigma 6 (0.1 to 10) | 9 | no |
| `aroonIndicator` | Aroon Indicator | period 25 (2 to 500, whole) | 26 | no |
| `averageDirectionalIndex` | Average Directional Index | period 14 (2 to 500, whole) | 28 | no |
| `averageDirectionalMovementRating` | Average Directional Movement Index Rating | period 14 (2 to 500, whole); lookback 13 (1 to 500, whole) | 41 | no |
| `averagePrice` | Average Price | none | 1 | no |
| `bullAndBearIndex` | Bull and Bear Index | none | 24 | no |
| `butterworthFilter` | Butterworth Filter | period 20 (2 to 500, whole) | 60 | no |
| `chopZone` | Chop Zone | emaLength 34 (1 to 500, whole); rangeLength 30 (2 to 500, whole) | 40 | no |
| `commoditySelectionIndex` | Commodity Selection Index | none | 50 | no |
| `coralTrend` | Coral Trend | period 21 (1 to 500, whole); volumeFactor 0.4 (0.1 to 1) | 40 | no |
| `correlationTrendIndicator` | Correlation Trend Indicator | period 20 (2 to 500, whole) | 20 | no |
| `deviationScaledMovingAverage` | Deviation Scaled Moving Average | period 40 (2 to 500, whole); rmsWindow 50 (2 to 500, whole) | 150 | no |
| `directionalMovementIndex` | Directional Movement Index | period 14 (2 to 500, whole) | 15 | no |
| `displacedMovingAverage` | Displaced Moving Average | period 3 (1 to 500, whole); shift 3 (1 to 500, whole) | 6 | no |
| `doubleExponentialMovingAverage` | Double Exponential Moving Average | period 21 (2 to 500, whole) | 41 | no |
| `dowTheoryTrend` | Dow Theory Trend | span 5 (1 to 20, whole); window 120 (10 to 500, whole) | 11 | no |
| `ehlersDecycler` | Ehlers Decycler | period 125 (4 to 500, whole) | 200 | no |
| `ehlersErrorCorrectingEma` | Ehlers Error Correcting EMA | period 20 (2 to 500, whole) | 40 | no |
| `ehlersGaussianFilter` | Ehlers Gaussian Filter | period 20 (2 to 500, whole); passes 4 (1 to 10, whole) | 2 | no |
| `ehlersHannFilter` | Ehlers Hann Window Filter | length 20 (2 to 500, whole) | 20 | no |
| `ehlersInstantaneousTrendline` | Ehlers Instantaneous Trendline | alpha 0.07 (0.01 to 0.5) | 150 | no |
| `ehlersRecursiveMedianFilter` | Ehlers Recursive Median Filter | period 12 (6 to 500, whole) | 5 | no |
| `ehlersSuperSmoother` | Ehlers Super Smoother | period 10 (2 to 500, whole) | 3 | no |
| `ehlersTrendflex` | Ehlers Trendflex | period 20 (4 to 500, whole) | 100 | no |
| `ehlersUltimateSmoother` | Ehlers Ultimate Smoother | period 20 (2 to 500, whole) | 40 | no |
| `elasticVolumeWeightedMovingAverage` | Elastic Volume Weighted Moving Average | period 20 (1 to 500, whole) | 20 | yes |
| `exponentialHullMovingAverage` | Exponential Hull Moving Average | period 20 (2 to 500, whole) | 60 | no |
| `fibonacciMovingAverages` | Fibonacci Moving Averages | none | 300 | no |
| `fractalAdaptiveMovingAverage` | Fractal Adaptive Moving Average | period 16 (2 to 500, whole) | 32 | no |
| `gannHiloActivator` | Gann HiLo Activator | period 3 (1 to 500, whole) | 10 | no |
| `gatorOscillator` | Gator Oscillator | jawPeriod 13 (2 to 500, whole); teethPeriod 8 (2 to 500, whole) | 100 | no |
| `geometricMovingAverage` | Geometric Moving Average | length 20 (1 to 500, whole) | 20 | no |
| `guppyMultipleMovingAverage` | Guppy Multiple Moving Average | none | 120 | no |
| `halftrend` | HalfTrend | none | 30 | no |
| `heikinAshi` | Heikin-Ashi | none | 20 | no |
| `heikinAshiSmoothed` | Smoothed Heikin Ashi | smoothLength 10 (1 to 500, whole) | 40 | no |
| `hilbertTransformTrendMode` | Hilbert Transform Trend vs Cycle Mode | alpha 0.07 (0.01 to 0.5); trendRun 15 (1 to 500, whole) | 150 | no |
| `holtLinearTrend` | Holt Linear Trend Smoothing | alpha 0.2 (0.01 to 1); beta 0.1 (0.01 to 1) | 2 | no |
| `hullMovingAverage` | Hull Moving Average | period 20 (2 to 500, whole) | 23 | no |
| `inertiaIndicator` | Inertia | period 10 (2 to 500, whole); smooth 14 (2 to 500, whole) | 40 | no |
| `kagiTrend` | Kagi Trend | reversal 0.04 (0.001 to 0.5) | 2 | no |
| `kalmanFilterTrend` | Kalman Filter Trend Line | motionNoise 0.000001 (1e-7 to 0.00001); measureNoise 0.0001 (0.00001 to 0.001) | 2 | no |
| `kaufmanAdaptiveMovingAverage` | Kaufman Adaptive Moving Average | period 10 (2 to 500, whole); slowPeriod 30 (2 to 500, whole) | 60 | no |
| `kaufmanEfficiencyRatio` | Kaufman Efficiency Ratio | period 10 (1 to 500, whole) | 11 | no |
| `laguerreFilter` | Laguerre Filter | gamma 0.8 (0.1 to 0.99) | 40 | no |
| `leastSquaresMovingAverage` | Least Squares Moving Average | period 25 (2 to 500, whole) | 25 | no |
| `linearRegressionAngle` | Linear Regression Angle | period 14 (2 to 500, whole) | 14 | no |
| `linearRegressionIntercept` | Linear Regression Intercept | period 14 (2 to 500, whole) | 14 | no |
| `linearRegressionSlope` | Linear Regression Slope | period 20 (2 to 500, whole) | 20 | no |
| `mcginleyDynamic` | McGinley Dynamic | period 14 (1 to 500, whole) | 100 | no |
| `medianPrice` | Median Price | none | 1 | no |
| `mesaAdaptiveMovingAverage` | MESA Adaptive Moving Average | fastLimit 0.5 (0.05 to 1); slowLimit 0.05 (0.005 to 0.5) | 100 | no |
| `midpointOfCloses` | Midpoint over Period | period 14 (1 to 500, whole) | 14 | no |
| `movingAverageSlope` | Moving Average Slope | period 20 (1 to 500, whole); lag 5 (1 to 500, whole) | 25 | no |
| `movingMedian` | Moving Median | windowSize 20 (2 to 500, whole) | 20 | no |
| `nickRypockTrailingReverse` | Nick Rypock Trailing Reverse | distance 0.02 (0.002 to 0.2) | 10 | no |
| `optimizedTrendTracker` | Optimized Trend Tracker | stopPercent 1.4 (0.1 to 10); cmoPeriod 9 (1 to 500, whole) | 30 | no |
| `parabolicSar` | Parabolic SAR | step 0.02 (0.001 to 0.5); maxStep 0.2 (0.01 to 1) | 2 | no |
| `piCycleTopIndicator` | Pi Cycle Top Indicator | shortCount 111 (1 to 500, whole); longCount 350 (1 to 500, whole) | 350 | no |
| `pointAndFigureTrend` | Point and Figure Trend | boxFraction 0.01 (0.001 to 0.1); reversal 3 (1 to 500, whole) | 2 | no |
| `polarizedFractalEfficiency` | Polarized Fractal Efficiency | period 10 (2 to 500, whole); smoothLength 5 (1 to 500, whole) | 40 | no |
| `rSquared` | R-Squared | period 14 (2 to 500, whole) | 14 | no |
| `randomWalkIndex` | Random Walk Index | span 8 (2 to 500, whole) | 9 | no |
| `rangeActionVerificationIndex` | Range Action Verification Index | fastLength 7 (1 to 500, whole); slowLength 65 (2 to 500, whole) | 65 | no |
| `rangeBars` | Range Bars | atrPeriod 14 (1 to 500, whole) | 30 | no |
| `rangeFilter` | Range Filter | period 100 (1 to 500, whole); multiplier 2.618 (0.1 to 10) | 200 | no |
| `regularizedExponentialMovingAverage` | Regularized Exponential Moving Average | period 20 (1 to 500, whole); lambda 0.5 (0.1 to 5) | 60 | no |
| `renkoTrend` | Renko Trend | atrPeriod 14 (1 to 500, whole) | 15 | no |
| `sineWeightedMovingAverage` | Sine Weighted Moving Average | period 21 (1 to 500, whole) | 21 | no |
| `smoothedMovingAverage` | Smoothed Moving Average | period 14 (1 to 500, whole) | 100 | no |
| `spearmanRankCorrelation` | Spearman Rank Correlation | period 20 (2 to 500, whole) | 20 | no |
| `supertrend` | Supertrend | period 10 (1 to 500, whole); multiplier 3 (0.1 to 10) | 60 | no |
| `symmetricallyWeightedMovingAverage` | Symmetrically Weighted Moving Average | none | 4 | no |
| `threeLineBreak` | Three Line Break | none | 2 | no |
| `tillsonT3MovingAverage` | Tillson T3 Moving Average | period 5 (1 to 500, whole); factor 0.7 (0.1 to 10) | 30 | no |
| `timeSeriesForecast` | Time Series Forecast | period 14 (2 to 500, whole) | 14 | no |
| `timeWeightedAveragePrice` | Time Weighted Average Price | window 20 (1 to 500, whole) | 20 | no |
| `trendDetectionIndex` | Trend Detection Index | period 20 (1 to 500, whole) | 60 | no |
| `trendIntensityIndex` | Trend Intensity Index | span 30 (1 to 500, whole); lookback 60 (2 to 500, whole) | 89 | no |
| `trendMagic` | Trend Magic | cciLength 20 (2 to 500, whole); atrLength 5 (1 to 500, whole) | 60 | no |
| `triangularMovingAverage` | Triangular Moving Average | firstLength 10 (1 to 500, whole); secondLength 11 (1 to 500, whole) | 20 | no |
| `tripleExponentialMovingAverage` | Triple Exponential Moving Average | period 21 (1 to 500, whole) | 63 | no |
| `twoYearMaMultiplier` | 2-Year MA Multiplier | period 240 (2 to 500, whole) | 240 | no |
| `typicalPrice` | Typical Price | none | 1 | no |
| `variableIndexDynamicAverage` | Variable Index Dynamic Average | momentumLength 9 (1 to 500, whole); period 20 (1 to 500, whole) | 100 | no |
| `verticalHorizontalFilter` | Vertical Horizontal Filter | period 28 (2 to 500, whole) | 29 | no |
| `volumeAdjustedMovingAverage` | Volume Adjusted Moving Average | weightUnits 20 (1 to 500, whole); averageWindow 20 (1 to 500, whole) | 20 | yes |
| `volumeWeightedMovingAverage` | Volume Weighted Moving Average | period 20 (1 to 500, whole) | 20 | yes |
| `vortexIndicator` | Vortex Indicator | period 14 (1 to 500, whole) | 15 | no |
| `weightedClosePrice` | Weighted Close Price | none | 1 | no |
| `weightedMovingAverage` | Weighted Moving Average | period 20 (1 to 500, whole) | 20 | no |
| `williamsAlligator` | Williams Alligator | lipsPeriod 5 (1 to 500, whole); lipsShift 3 (0 to 500, whole); jawPeriod 13 (1 to 500, whole); jawShift 8 (0 to 500, whole) | 80 | no |
| `zeroLagExponentialMovingAverage` | Zero Lag Exponential Moving Average | period 20 (1 to 500, whole); lag 9 (1 to 500, whole) | 60 | no |
| `zigzagIndicator` | ZigZag Indicator | turn 0.05 (0.01 to 0.5) | 2 | no |

## Momentum

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `arBrIndicator` | AR and BR Indicator | period 26 (1 to 500, whole) | 26 | no |
| `autocorrelationOfReturns` | Autocorrelation of Returns | count 20 (2 to 500, whole) | 22 | no |
| `balanceOfPower` | Balance of Power | period 14 (1 to 500, whole) | 14 | no |
| `centerOfGravityOscillator` | Center of Gravity Oscillator | window 10 (2 to 500, whole) | 10 | no |
| `chandeForecastOscillator` | Chande Forecast Oscillator | span 14 (2 to 500, whole) | 14 | no |
| `closeLocationValue` | Close Location Value | none | 1 | no |
| `connorsRsi` | Connors RSI | shortPeriod 3 (1 to 500, whole); streakPeriod 2 (1 to 500, whole); rankLength 100 (1 to 500, whole) | 102 | no |
| `coppockCurve` | Coppock Curve | longSpan 14 (1 to 500, whole); shortSpan 11 (1 to 500, whole); smoothing 10 (1 to 500, whole) | 24 | no |
| `crIndicator` | CR Energy Indicator | period 26 (1 to 500, whole) | 27 | no |
| `cumulativeRsi` | Cumulative RSI | period 2 (1 to 500, whole) | 20 | no |
| `decyclerOscillator` | Decycler Oscillator | fastCutoff 100 (2 to 500, whole); slowCutoff 125 (2 to 500, whole) | 250 | no |
| `demarkerIndicator` | DeMarker Indicator | period 14 (1 to 500, whole) | 15 | no |
| `derivativeOscillator` | Derivative Oscillator | rsiPeriod 14 (1 to 500, whole); firstSmoothing 5 (1 to 500, whole); secondSmoothing 3 (1 to 500, whole); baseLength 9 (1 to 500, whole) | 60 | no |
| `detrendedPriceOscillator` | Detrended Price Oscillator | period 20 (1 to 500, whole); shift 11 (1 to 500, whole) | 20 | no |
| `directionalTrendIndex` | Directional Trend Index | firstLength 14 (1 to 500, whole); secondLength 10 (1 to 500, whole); thirdLength 5 (1 to 500, whole) | 50 | no |
| `doubleSmoothedStochastic` | Double Smoothed Stochastic | period 13 (2 to 200, whole); smooth 8 (1 to 200, whole) | 39 | no |
| `dynamicMomentumIndex` | Dynamic Momentum Index | baseLength 14 (2 to 200, whole); minLength 5 (1 to 100, whole); maxLength 30 (14 to 500, whole) | 31 | no |
| `ehlersAdaptiveRsi` | Ehlers Adaptive RSI | minLength 3 (1 to 100, whole); maxLength 25 (2 to 100, whole) | 60 | no |
| `ehlersBandpassFilter` | Ehlers Bandpass Filter | period 20 (2 to 200, whole); bandwidth 0.3 (0.01 to 1) | 150 | no |
| `ehlersCorrelationCycle` | Ehlers Correlation Cycle | period 20 (3 to 200, whole) | 20 | no |
| `ehlersCyberCycle` | Ehlers Cyber Cycle | alpha 0.07 (0.001 to 0.5) | 150 | no |
| `ehlersHighPassFilter` | Ehlers High-Pass Filter | period 48 (2 to 500, whole) | 100 | no |
| `ehlersLeadingIndicator` | Ehlers Leading Indicator | none | 40 | no |
| `ehlersMesaStochastic` | Ehlers MESA Stochastic | highPassPeriod 48 (4 to 500, whole); smoothPeriod 10 (2 to 200, whole); window 20 (2 to 500, whole) | 150 | no |
| `ehlersReflex` | Ehlers Reflex | period 10 (2 to 200, whole); lookback 20 (2 to 500, whole) | 60 | no |
| `ehlersRoofingFilter` | Ehlers Roofing Filter | highPeriod 48 (2 to 500, whole); smoothPeriod 10 (2 to 200, whole) | 120 | no |
| `ehlersSuperPassbandFilter` | Ehlers Super Passband Filter | fastPeriod 40 (2 to 500, whole); slowPeriod 60 (2 to 500, whole); bandWindow 50 (2 to 500, whole) | 60 | no |
| `ehlersTruncatedBandpass` | Ehlers Truncated Bandpass Filter | windowSize 10 (3 to 500, whole); cyclePeriod 20 (2 to 500, whole); bandwidth 0.1 (0.01 to 1) | 10 | no |
| `ehlersUniversalOscillator` | Ehlers Universal Oscillator | band 20 (4 to 200, whole) | 300 | no |
| `elderRayIndex` | Elder-Ray Index | period 13 (2 to 500, whole) | 13 | no |
| `empiricalModeDecomposition` | Empirical Mode Decomposition | period 20 (2 to 500, whole); window 50 (2 to 500, whole); lineFraction 0.1 (0.01 to 1) | 60 | no |
| `ergodicCandlestickOscillator` | Ergodic Candlestick Oscillator | longPeriod 32 (2 to 500, whole); shortPeriod 12 (2 to 500, whole) | 43 | no |
| `evenBetterSinewave` | Even Better Sinewave | highPassLength 40 (8 to 500, whole); smootherPeriod 10 (2 to 100, whole) | 60 | no |
| `fisherTransform` | Fisher Transform | window 10 (2 to 500, whole) | 30 | no |
| `hilbertDominantCyclePeriod` | Hilbert Transform Dominant Cycle Period | none | 60 | no |
| `hilbertDominantCyclePhase` | Hilbert Transform Dominant Cycle Phase | none | 60 | no |
| `hilbertPhasorComponents` | Hilbert Transform Phasor Components | none | 60 | no |
| `internalBarStrength` | Internal Bar Strength | none | 1 | no |
| `intradayMomentumIndex` | Intraday Momentum Index | window 14 (2 to 500, whole) | 14 | no |
| `kdjIndicator` | KDJ Indicator | period 9 (2 to 500, whole) | 30 | no |
| `knowSureThing` | Know Sure Thing | none | 45 | no |
| `laguerreRsi` | Laguerre RSI | gamma 0.5 (0.1 to 0.99) | 60 | no |
| `mesaSineWave` | MESA Sine Wave | none | 100 | no |
| `momentumPinball` | Momentum Pinball | period 3 (2 to 100, whole) | 12 | no |
| `noiseEliminationTechnology` | Noise Elimination Technology | period 10 (2 to 500, whole) | 40 | no |
| `prettyGoodOscillator` | Pretty Good Oscillator | length 14 (2 to 500, whole) | 100 | no |
| `priceMomentumOscillator` | Price Momentum Oscillator | smoothLength 35 (2 to 500, whole); lineLength 20 (2 to 500, whole) | 150 | no |
| `priceZoneOscillator` | Price Zone Oscillator | length 14 (1 to 500, whole) | 60 | no |
| `pringSpecialK` | Pring's Special K | none | 130 | no |
| `psychologicalLine` | Psychological Line | window 12 (1 to 500, whole) | 13 | no |
| `qstickIndicator` | QStick | period 8 (1 to 500, whole) | 8 | no |
| `quantitativeQualitativeEstimation` | Quantitative Qualitative Estimation | bandMultiplier 4.236 (0.1 to 10) | 150 | no |
| `rainbowOscillator` | Rainbow Oscillator | none | 11 | no |
| `rangeExpansionIndex` | Range Expansion Index | span 8 (1 to 500, whole) | 10 | no |
| `relativeMomentumIndex` | Relative Momentum Index | momentum 5 (1 to 500, whole); period 14 (1 to 500, whole) | 19 | no |
| `relativeVigorIndex` | Relative Vigor Index | window 10 (1 to 500, whole) | 13 | no |
| `reverseEmaIndicator` | Reverse EMA Indicator | alpha 0.1 (0.01 to 0.5) | 200 | no |
| `reverseEngineeredRsi` | Reverse Engineered RSI | period 14 (2 to 500, whole); target 50 (1 to 99, whole) | 29 | no |
| `rsiBollingerBands` | Bollinger Bands on RSI | period 14 (2 to 500, whole); bandCount 20 (2 to 500, whole); deviations 2 (0.1 to 10) | 34 | no |
| `schaffTrendCycle` | Schaff Trend Cycle | fastLength 23 (1 to 500, whole); slowLength 50 (1 to 500, whole); cycle 10 (1 to 500, whole); smooth 0.5 (0.01 to 1) | 150 | no |
| `sentimentZoneOscillator` | Sentiment Zone Oscillator | period 14 (1 to 500, whole) | 41 | no |
| `slowStochastic` | Slow Stochastic | period 14 (2 to 500, whole); smoothing 3 (1 to 500, whole) | 40 | no |
| `smiErgodicIndicator` | SMI Ergodic Indicator | firstSmoothing 5 (1 to 500, whole); secondSmoothing 20 (1 to 500, whole); signalSmoothing 5 (1 to 500, whole) | 100 | no |
| `smoothedRateOfChange` | Smoothed Rate of Change | emaPeriod 13 (1 to 500, whole); lagPeriod 21 (1 to 500, whole) | 60 | no |
| `squeezeMomentumIndicator` | Squeeze Momentum Indicator | period 20 (2 to 500, whole) | 60 | no |
| `stochasticMomentumIndex` | Stochastic Momentum Index | window 10 (2 to 500, whole); smoothing 3 (1 to 500, whole) | 40 | no |
| `stochasticRsi` | Stochastic RSI | period 14 (2 to 500, whole) | 100 | no |
| `swingIndex` | Swing Index | none | 2 | no |
| `tradersDynamicIndex` | Traders Dynamic Index | rsiPeriod 13 (2 to 500, whole); priceLength 2 (1 to 500, whole); signalLength 7 (1 to 500, whole) | 60 | no |
| `trendContinuationFactor` | Trend Continuation Factor | window 35 (1 to 500, whole) | 36 | no |
| `trendTriggerFactor` | Trend Trigger Factor | span 15 (1 to 500, whole) | 30 | no |
| `trix` | TRIX | period 15 (1 to 500, whole) | 47 | no |
| `trueStrengthIndex` | True Strength Index | firstSmoothing 25 (1 to 500, whole); secondSmoothing 13 (1 to 500, whole) | 100 | no |
| `ultimateOscillator` | Ultimate Oscillator | shortPeriod 7 (1 to 500, whole); mediumPeriod 14 (1 to 500, whole); longPeriod 28 (1 to 500, whole) | 29 | no |
| `upDownStreak` | Up and Down Streak | none | 2 | no |
| `vossPredictiveFilter` | Voss Predictive Filter | period 20 (2 to 500, whole); bandwidth 0.25 (0.05 to 1) | 150 | no |
| `wavetrendOscillator` | WaveTrend Oscillator | channelLength 10 (1 to 500, whole); waveLength 21 (1 to 500, whole); channelScale 0.015 (0.001 to 0.1) | 120 | no |
| `williamsAccumulationDistribution` | Williams Accumulation Distribution | changeLength 20 (1 to 500, whole) | 21 | no |
| `zeroLagMacd` | Zero Lag MACD | fastLength 12 (1 to 500, whole); slowLength 26 (1 to 500, whole); signalLength 9 (1 to 500, whole) | 50 | no |

## Volatility

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `bollingerBandwidthPercentile` | Bollinger Bandwidth Percentile | bandLength 20 (2 to 500, whole); deviations 2 (0.1 to 10); rankLength 252 (2 to 500, whole) | 271 | no |
| `chaikinVolatility` | Chaikin Volatility | span 10 (2 to 500, whole) | 20 | no |
| `downsideDeviation` | Downside Deviation | length 20 (2 to 500, whole) | 21 | no |
| `elderMarketThermometer` | Elder's Market Thermometer | length 22 (2 to 500, whole) | 23 | no |
| `ewmaVolatility` | EWMA Volatility | decay 0.94 (0.5 to 0.999) | 101 | no |
| `expectedShortfall` | Expected Shortfall | window 100 (20 to 500, whole) | 101 | no |
| `fractalDimensionIndex` | Fractal Dimension Index | lookback 30 (3 to 500, whole) | 30 | no |
| `gainToPainRatio` | Gain to Pain Ratio | window 100 (20 to 500, whole) | 101 | no |
| `garchVolatility` | GARCH Volatility | alpha 0.1 (0.01 to 0.99); beta 0.85 (0.01 to 0.99) | 101 | no |
| `garmanKlassVolatility` | Garman-Klass Volatility | window 20 (2 to 500, whole) | 20 | no |
| `gopalakrishnanRangeIndex` | Gopalakrishnan Range Index | window 5 (2 to 500, whole) | 5 | no |
| `historicalValueAtRisk` | Historical Value at Risk | window 100 (20 to 500, whole) | 101 | no |
| `historicalVolatility` | Historical Volatility | lookback 20 (2 to 500, whole) | 21 | no |
| `historicalVolatilityRatio` | Historical Volatility Ratio | longWindow 100 (10 to 500, whole) | 101 | no |
| `hurstExponent` | Hurst Exponent | window 100 (20 to 500, whole) | 101 | no |
| `kurtosisOfReturns` | Kurtosis of Returns | lookback 30 (5 to 500, whole) | 31 | no |
| `massIndex` | Mass Index | emaLength 9 (2 to 100, whole); sumLength 25 (1 to 500, whole) | 60 | no |
| `meanAbsoluteDeviation` | Mean Absolute Deviation | window 20 (3 to 500, whole) | 20 | no |
| `meanReversionHalfLife` | Mean Reversion Half-Life | pairCount 100 (10 to 500, whole) | 101 | no |
| `medianAbsoluteDeviation` | Median Absolute Deviation | window 20 (3 to 500, whole) | 20 | no |
| `parkinsonVolatility` | Parkinson Volatility | span 20 (2 to 500, whole) | 20 | no |
| `relativeVolatilityIndex` | Relative Volatility Index | deviationLength 10 (2 to 200, whole); smoothLength 14 (2 to 200, whole) | 23 | no |
| `rogersSatchellVolatility` | Rogers-Satchell Volatility | window 20 (3 to 500, whole) | 20 | no |
| `rollingCalmarRatio` | Rolling Calmar Ratio | window 100 (5 to 500, whole) | 100 | no |
| `rollingMaximumDrawdown` | Rolling Maximum Drawdown | window 100 (5 to 500, whole) | 100 | no |
| `rollingSharpeRatio` | Rolling Sharpe Ratio | window 30 (3 to 500, whole) | 31 | no |
| `rollingSortinoRatio` | Rolling Sortino Ratio | window 30 (3 to 500, whole) | 31 | no |
| `shannonEntropyOfReturns` | Shannon Entropy of Returns | window 50 (5 to 500, whole) | 51 | no |
| `skewnessOfReturns` | Skewness of Returns | window 30 (3 to 500, whole) | 31 | no |
| `standardErrorOfRegression` | Standard Error of Regression | window 21 (3 to 500, whole) | 21 | no |
| `trueRange` | True Range | none | 2 | no |
| `ulcerIndex` | Ulcer Index | period 14 (2 to 500, whole) | 27 | no |
| `varianceRatio` | Variance Ratio | returnCount 100 (10 to 500, whole); holdCount 5 (2 to 50, whole) | 101 | no |
| `volatilityRatio` | Volatility Ratio | period 14 (2 to 500, whole) | 16 | no |
| `williamsVixFix` | Williams VIX Fix | period 22 (2 to 500, whole) | 22 | no |
| `yangZhangVolatility` | Yang-Zhang Volatility | period 20 (2 to 500, whole) | 21 | no |

## Bands and channels

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `accelerationBands` | Acceleration Bands | period 20 (1 to 500, whole) | 20 | no |
| `andrewsPitchfork` | Andrews' Pitchfork | sideCount 5 (1 to 50, whole); lookBack 150 (10 to 500, whole) | 11 | no |
| `camarillaPivotPoints` | Camarilla Pivot Points | none | 6 | no |
| `centralPivotRange` | Central Pivot Range | none | 6 | no |
| `darvasBox` | Darvas Box | quietCandles 3 (1 to 20, whole) | 8 | no |
| `demarkPivotPoints` | DeMark Pivot Points | none | 6 | no |
| `ehlersUltimateBands` | Ehlers Ultimate Bands | period 20 (2 to 500, whole) | 20 | no |
| `fibonacciPivotPoints` | Fibonacci Pivot Points | none | 6 | no |
| `fractalChaosBands` | Fractal Chaos Bands | none | 5 | no |
| `gannSquareOfNine` | Gann Square of Nine | lookback 55 (2 to 500, whole) | 55 | no |
| `hurstBands` | Hurst Bands | period 20 (1 to 500, whole) | 20 | no |
| `linearRegressionChannel` | Linear Regression Channel | period 100 (2 to 500, whole) | 100 | no |
| `marketProfileTpo` | Market Profile (TPO) | span 100 (2 to 500, whole); binCount 24 (2 to 200, whole) | 100 | no |
| `murreyMathLines` | Murrey Math Lines | frame 64 (2 to 500, whole) | 64 | no |
| `nadarayaWatsonEnvelope` | Nadaraya-Watson Envelope | bandwidth 8 (1 to 100, whole); bandMultiple 3 (0.1 to 10) | 30 | no |
| `pivotPoints` | Pivot Points | none | 2 | no |
| `previousDayHighAndLow` | Previous Day High and Low | none | 1 | no |
| `projectionBands` | Projection Bands | period 14 (2 to 500, whole) | 14 | no |
| `raffRegressionChannel` | Raff Regression Channel | period 100 (2 to 500, whole) | 100 | no |
| `speedResistanceLines` | Speed Resistance Lines | lookBack 55 (2 to 500, whole) | 2 | no |
| `sslChannel` | SSL Channel | period 10 (2 to 500, whole) | 20 | no |
| `standardErrorBands` | Standard Error Bands | period 21 (3 to 500, whole); smoothing 3 (1 to 50, whole); deviations 2 (0.1 to 10) | 23 | no |
| `supportAndResistanceLevels` | Support and Resistance Levels | side 5 (1 to 50, whole); lookBack 150 (1 to 500, whole) | 11 | no |
| `tironeLevels` | Tirone Levels | lookBack 20 (2 to 500, whole) | 20 | no |
| `vwapBands` | VWAP Standard Deviation Bands | period 20 (2 to 500, whole); deviations 2 (0.1 to 10) | 20 | yes |
| `woodiePivotPoints` | Woodie Pivot Points | none | 6 | no |

## Volume

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `accumulationDistributionLine` | Accumulation/Distribution Line | lookback 20 (1 to 500, whole) | 22 | yes |
| `anchoredVwap` | Anchored VWAP | lookback 50 (1 to 500, whole) | 50 | yes |
| `chaikinMoneyFlow` | Chaikin Money Flow | windowSize 20 (1 to 500, whole) | 20 | yes |
| `chaikinOscillator` | Chaikin Oscillator | fastPeriod 3 (1 to 500, whole); slowPeriod 10 (1 to 500, whole) | 30 | yes |
| `cumulativeVolumeDelta` | Cumulative Volume Delta | none | 2 | yes |
| `easeOfMovement` | Ease of Movement | period 14 (1 to 500, whole) | 15 | yes |
| `finiteVolumeElements` | Finite Volume Elements | lookback 22 (1 to 500, whole); cutoffRate 0.003 (0.0003 to 0.03) | 23 | yes |
| `forceIndex` | Force Index | period 13 (1 to 500, whole) | 40 | yes |
| `intradayIntensity` | Intraday Intensity | windowSize 21 (1 to 500, whole) | 21 | yes |
| `klingerVolumeOscillator` | Klinger Volume Oscillator | fastPeriod 34 (1 to 500, whole); slowPeriod 55 (1 to 500, whole) | 150 | yes |
| `marketFacilitationIndex` | Market Facilitation Index | none | 2 | yes |
| `moneyFlowIndex` | Money Flow Index | period 14 (1 to 500, whole) | 15 | yes |
| `negativeVolumeIndex` | Negative Volume Index | averagePeriod 255 (1 to 500, whole) | 255 | yes |
| `netVolume` | Net Volume | none | 2 | yes |
| `onBalanceVolume` | On-Balance Volume | lookback 20 (1 to 500, whole) | 22 | yes |
| `percentageVolumeOscillator` | Percentage Volume Oscillator | fastPeriod 12 (1 to 500, whole); slowPeriod 26 (1 to 500, whole) | 60 | yes |
| `positiveVolumeIndex` | Positive Volume Index | averagePeriod 255 (1 to 500, whole) | 255 | yes |
| `priceVolumeCorrelation` | Price and Volume Correlation | windowLength 20 (2 to 500, whole) | 20 | yes |
| `priceVolumeTrend` | Price Volume Trend | averagePeriod 10 (1 to 500, whole) | 11 | yes |
| `rollingVwap` | Rolling VWAP | windowLength 20 (1 to 500, whole) | 20 | yes |
| `tradeVolumeIndex` | Trade Volume Index | minimumMove 0.001 (0.0001 to 0.1) | 2 | yes |
| `twiggsMoneyFlow` | Twiggs Money Flow | period 21 (1 to 500, whole) | 22 | yes |
| `upDownVolumeRatio` | Up and Down Volume Ratio | lookback 50 (1 to 500, whole) | 51 | yes |
| `volumeFlowIndicator` | Volume Flow Indicator | cutoffWindow 30 (2 to 500, whole); sumWindow 130 (1 to 500, whole); capFactor 2.5 (0.5 to 10); smoothing 0.5 (0.01 to 1) | 160 | yes |
| `volumeMovingAverage` | Volume Moving Average | period 20 (1 to 500, whole) | 20 | yes |
| `volumeOscillator` | Volume Oscillator | fastPeriod 5 (1 to 500, whole); slowPeriod 10 (1 to 500, whole) | 30 | yes |
| `volumePriceConfirmationIndicator` | Volume Price Confirmation Indicator | wideWindow 50 (1 to 500, whole); narrowWindow 10 (1 to 500, whole) | 50 | yes |
| `volumeProfile` | Volume Profile | lookback 100 (2 to 500, whole); binCount 24 (1 to 500, whole) | 100 | yes |
| `volumeRateOfChange` | Volume Rate of Change | period 14 (1 to 500, whole) | 15 | yes |
| `volumeRatioIndicator` | Volume Ratio | lookback 26 (1 to 500, whole) | 27 | yes |
| `volumeWeightedMacd` | Volume Weighted MACD | fastPeriod 12 (1 to 500, whole); slowPeriod 26 (1 to 500, whole); signalPeriod 9 (1 to 500, whole) | 34 | yes |
| `volumeZoneOscillator` | Volume Zone Oscillator | period 14 (1 to 500, whole) | 40 | yes |
| `williamsVariableAccumulationDistribution` | Williams Variable Accumulation Distribution | lookback 24 (1 to 500, whole) | 24 | yes |

## Candlestick patterns

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `aboveTheStomach` | Above the Stomach | none | 11 | no |
| `advanceBlock` | Advance Block | none | 12 | no |
| `bearishAbandonedBaby` | Bearish Abandoned Baby | none | 12 | no |
| `bearishBeltHold` | Bearish Belt Hold | none | 11 | no |
| `bearishCounterattack` | Bearish Counterattack | none | 12 | no |
| `bearishEngulfing` | Bearish Engulfing | none | 12 | no |
| `bearishHarami` | Bearish Harami | none | 12 | no |
| `bearishHaramiCross` | Bearish Harami Cross | none | 12 | no |
| `bearishKicker` | Bearish Kicker | none | 13 | no |
| `belowTheStomach` | Below the Stomach | none | 11 | no |
| `breakawayPattern` | Breakaway | none | 15 | no |
| `bullishAbandonedBaby` | Bullish Abandoned Baby | none | 12 | no |
| `bullishBeltHold` | Bullish Belt Hold | none | 11 | no |
| `bullishCounterattack` | Bullish Counterattack | none | 12 | no |
| `bullishEngulfing` | Bullish Engulfing | none | 11 | no |
| `bullishHarami` | Bullish Harami | none | 12 | no |
| `bullishHaramiCross` | Bullish Harami Cross | none | 12 | no |
| `bullishKicker` | Bullish Kicker | none | 12 | no |
| `closingMarubozu` | Closing Marubozu | none | 11 | no |
| `concealingBabySwallow` | Concealing Baby Swallow | none | 14 | no |
| `darkCloudCover` | Dark Cloud Cover | none | 12 | no |
| `doji` | Doji | none | 1 | no |
| `dojiStar` | Doji Star | none | 12 | no |
| `downsideGapThreeMethods` | Downside Gap Three Methods | none | 13 | no |
| `downsideTasukiGap` | Downside Tasuki Gap | none | 16 | no |
| `dragonflyDoji` | Dragonfly Doji | none | 11 | no |
| `eveningDojiStar` | Evening Doji Star | none | 13 | no |
| `eveningStar` | Evening Star | none | 13 | no |
| `fallingThreeMethods` | Falling Three Methods | none | 16 | no |
| `fallingWindow` | Falling Window | none | 2 | no |
| `gapSideBySideWhiteLines` | Side-by-Side White Lines | none | 12 | no |
| `gravestoneDoji` | Gravestone Doji | none | 11 | no |
| `hammer` | Hammer | none | 12 | no |
| `hangingMan` | Hanging Man | none | 12 | no |
| `highWaveCandle` | High-Wave Candle | none | 1 | no |
| `hikkakePattern` | Hikkake Pattern | none | 7 | no |
| `homingPigeon` | Homing Pigeon | none | 12 | no |
| `hookReversal` | Hook Reversal | nearShare 0.25 (0.05 to 0.5) | 11 | no |
| `identicalThreeCrows` | Identical Three Crows | none | 13 | no |
| `inNeckPattern` | In-Neck Pattern | none | 12 | no |
| `insideBar` | Inside Bar | none | 2 | no |
| `invertedHammer` | Inverted Hammer | none | 11 | no |
| `keyReversal` | Key Reversal | none | 11 | no |
| `ladderBottom` | Ladder Bottom | none | 16 | no |
| `longLeggedDoji` | Long-Legged Doji | none | 1 | no |
| `longLineCandle` | Long Line Candle | none | 11 | no |
| `marubozu` | Marubozu | none | 11 | no |
| `matHold` | Mat Hold | none | 16 | no |
| `matchingLow` | Matching Low | none | 13 | no |
| `meetingLines` | Meeting Lines | none | 12 | no |
| `modifiedHikkakePattern` | Modified Hikkake Pattern | none | 7 | no |
| `morningDojiStar` | Morning Doji Star | none | 13 | no |
| `morningStar` | Morning Star | none | 13 | no |
| `onNeckPattern` | On-Neck Pattern | none | 12 | no |
| `outsideBar` | Outside Bar | none | 2 | no |
| `piercingPattern` | Piercing Pattern | none | 12 | no |
| `pinBar` | Pin Bar | none | 11 | no |
| `rickshawMan` | Rickshaw Man | none | 1 | no |
| `risingThreeMethods` | Rising Three Methods | none | 16 | no |
| `risingWindow` | Rising Window | none | 2 | no |
| `separatingLines` | Separating Lines | none | 16 | no |
| `shootingStar` | Shooting Star | none | 11 | no |
| `shortLineCandle` | Short Line Candle | none | 11 | no |
| `smashDayPattern` | Smash Day Pattern | none | 3 | no |
| `spinningTop` | Spinning Top | none | 1 | no |
| `stalledPattern` | Stalled Pattern | none | 13 | no |
| `stickSandwich` | Stick Sandwich | none | 16 | no |
| `takuriLine` | Takuri Line | none | 11 | no |
| `threeBlackCrows` | Three Black Crows | none | 13 | no |
| `threeInsideDown` | Three Inside Down | none | 13 | no |
| `threeInsideUp` | Three Inside Up | none | 13 | no |
| `threeLineStrike` | Three-Line Strike | none | 4 | no |
| `threeOutsideDown` | Three Outside Down | none | 13 | no |
| `threeOutsideUp` | Three Outside Up | none | 13 | no |
| `threeStarsInTheSouth` | Three Stars in the South | none | 12 | no |
| `threeWhiteSoldiers` | Three White Soldiers | trend 10 (2 to 500, whole) | 13 | no |
| `thrustingPattern` | Thrusting Pattern | trend 10 (2 to 500, whole) | 12 | no |
| `tristarPattern` | Tristar Pattern | trend 10 (2 to 500, whole) | 13 | no |
| `tweezerBottom` | Tweezer Bottom | trend 10 (2 to 500, whole) | 11 | no |
| `tweezerTop` | Tweezer Top | trend 10 (2 to 500, whole) | 12 | no |
| `twoCrows` | Two Crows | trend 10 (2 to 500, whole) | 13 | no |
| `uniqueThreeRiverBottom` | Unique Three River Bottom | trend 10 (2 to 500, whole) | 13 | no |
| `upsideGapThreeMethods` | Upside Gap Three Methods | trend 10 (2 to 500, whole) | 13 | no |
| `upsideGapTwoCrows` | Upside Gap Two Crows | trend 10 (2 to 500, whole) | 13 | no |
| `upsideTasukiGap` | Upside Tasuki Gap | trend 10 (2 to 500, whole) | 16 | no |

## Chart patterns

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `abcdPattern` | AB=CD Pattern | tolerance 0.05 (0.01 to 0.5) | 11 | no |
| `ascendingChannel` | Ascending Channel | span 5 (1 to 50, whole); slopeGap 0.3 (0.05 to 1) | 60 | no |
| `ascendingTriangle` | Ascending Triangle | side 5 (1 to 50, whole); flatLimit 0.01 (0.001 to 0.1); slopeLimit 0.02 (0.002 to 0.2) | 120 | no |
| `batPattern` | Bat Pattern | tolerance 0.05 (0.01 to 0.5) | 11 | no |
| `bearFlag` | Bear Flag | poleAtr 3 (0.5 to 10); flagDepth 0.5 (0.1 to 1) | 40 | no |
| `breakOfStructure` | Break of Structure | side 5 (1 to 50, whole) | 30 | no |
| `broadeningFormation` | Broadening Formation | pivotRadius 5 (1 to 50, whole); expansion 0.005 (0.001 to 0.05) | 130 | no |
| `bullFlag` | Bull Flag | poleAtr 3 (0.5 to 10); flagDepth 0.5 (0.1 to 1) | 40 | no |
| `bumpAndRunReversal` | Bump and Run Reversal | bumpRatio 2 (1 to 10) | 30 | no |
| `butterflyPattern` | Butterfly Pattern | tolerance 0.05 (0.01 to 0.5) | 11 | no |
| `changeOfCharacter` | Change of Character | side 5 (1 to 50, whole) | 30 | no |
| `crabPattern` | Crab Pattern | tolerance 0.05 (0.01 to 0.3); window 150 (11 to 500, whole) | 11 | no |
| `cupAndHandle` | Cup and Handle | rimTolerance 0.05 (0.01 to 0.2) | 60 | no |
| `cypherPattern` | Cypher Pattern | tolerance 0.05 (0.01 to 0.5) | 30 | no |
| `deadCatBounce` | Dead Cat Bounce | fallAtr 3 (0.5 to 10) | 30 | no |
| `descendingChannel` | Descending Channel | window 60 (20 to 500, whole) | 60 | no |
| `descendingTriangle` | Descending Triangle | window 120 (20 to 500, whole); flatLimit 0.01 (0.001 to 0.1); slopeLimit 0.02 (0.001 to 0.1) | 120 | no |
| `diamondBottom` | Diamond Bottom | window 150 (40 to 500, whole) | 30 | no |
| `diamondTop` | Diamond Top | none | 130 | no |
| `doubleBottom` | Double Bottom | window 150 (40 to 500, whole) | 40 | no |
| `doubleTop` | Double Top | window 150 (40 to 500, whole) | 40 | no |
| `fairValueGap` | Fair Value Gap | gapShare 0.001 (0.0001 to 0.01) | 3 | no |
| `fallingWedge` | Falling Wedge | window 120 (20 to 500, whole); slopeLimit 0.02 (0.001 to 0.1) | 120 | no |
| `gartleyPattern` | Gartley Pattern | lookBack 150 (20 to 500, whole) | 11 | no |
| `headAndShoulders` | Head and Shoulders | window 100 (30 to 500, whole) | 30 | no |
| `inverseHeadAndShoulders` | Inverse Head and Shoulders | window 150 (40 to 500, whole) | 40 | no |
| `invertedCupAndHandle` | Inverted Cup and Handle | none | 60 | no |
| `islandReversal` | Island Reversal | none | 8 | no |
| `liquiditySweep` | Liquidity Sweep | lookBack 150 (30 to 500, whole) | 30 | no |
| `measuredMoveDown` | Measured Move Down | window 150 (30 to 500, whole) | 30 | no |
| `measuredMoveUp` | Measured Move Up | lookback 150 (30 to 500, whole) | 30 | no |
| `oneTwoThreeReversal` | 1-2-3 Reversal Pattern | lookback 150 (30 to 500, whole) | 30 | no |
| `orderBlock` | Order Block | moveAtr 2 (0.5 to 10) | 40 | no |
| `pennantPattern` | Pennant | lookback 150 (40 to 500, whole) | 40 | no |
| `pipeBottom` | Pipe Bottom | none | 17 | no |
| `pipeTop` | Pipe Top | none | 17 | no |
| `premiumAndDiscountZones` | Premium and Discount Zones | lookback 150 (30 to 500, whole) | 30 | no |
| `quasimodoPattern` | Quasimodo Pattern | lookback 150 (30 to 500, whole) | 30 | no |
| `rectanglePattern` | Rectangle | tolerance 0.02 (0.001 to 0.2) | 130 | no |
| `risingWedge` | Rising Wedge | slopeLimit 0.02 (0.001 to 0.5) | 120 | no |
| `rossHook` | Ross Hook | lookback 150 (30 to 500, whole) | 30 | no |
| `roundingBottom` | Rounding Bottom | none | 120 | no |
| `roundingTop` | Rounding Top | none | 120 | no |
| `sharkPattern` | Shark Pattern | tolerance 0.05 (0 to 0.5) | 11 | no |
| `symmetricalTriangle` | Symmetrical Triangle | slopeLimit 0.02 (0.001 to 0.5) | 120 | no |
| `threeDrivesPattern` | Three Drives Pattern | tolerance 0.05 (0.01 to 0.5) | 30 | no |
| `tripleBottom` | Triple Bottom | levelBand 0.02 (0.001 to 0.2); reboundRise 0.03 (0.001 to 0.5) | 40 | no |
| `tripleTop` | Triple Top | levelBand 0.02 (0.001 to 0.2); dipDrop 0.03 (0.001 to 0.5) | 40 | no |
| `twoBReversal` | 2B Reversal | none | 12 | no |
| `vShapedReversal` | V-Shaped Reversal | minMove 0.03 (0.005 to 0.5) | 40 | no |
| `volatilityContractionPattern` | Volatility Contraction Pattern | minDepth 2 (0.1 to 20) | 60 | no |
| `wolfeWave` | Wolfe Wave | none | 15 | no |
| `wyckoffSpring` | Wyckoff Spring | rangeLength 40 (5 to 200, whole) | 50 | no |
| `wyckoffUpthrust` | Wyckoff Upthrust | rangeLength 40 (5 to 200, whole) | 50 | no |

## Signals and setups

| Indicator | Name | Settings | Candles | Volume |
| --- | --- | --- | ---: | --- |
| `chandeKrollStop` | Chande Kroll Stop | period 10 (2 to 500, whole); factor 1 (0.1 to 10); window 9 (1 to 500, whole) | 19 | no |
| `doubleSevens` | Double 7s | averagePeriod 200 (2 to 500, whole); window 7 (1 to 500, whole) | 200 | no |
| `dualThrust` | Dual Thrust | dayCount 4 (1 to 500, whole); upShare 0.5 (0.1 to 10); downShare 0.5 (0.1 to 10) | 5 | no |
| `elderImpulseSystem` | Elder Impulse System | impulseLength 13 (2 to 500, whole); fastLength 12 (2 to 500, whole); slowLength 26 (2 to 500, whole); signalLength 9 (2 to 500, whole) | 80 | no |
| `granvilleRules` | Granville's Eight Rules | averagePeriod 20 (2 to 500, whole) | 21 | no |
| `hiddenRsiDivergence` | Hidden RSI Divergence | rsiPeriod 14 (2 to 500, whole); swingSide 5 (1 to 500, whole); trendLength 20 (2 to 500, whole) | 60 | no |
| `holyGrailSetup` | Holy Grail Setup | adxPeriod 14 (2 to 500, whole); averagePeriod 20 (2 to 500, whole); adxLevel 30 (1 to 100) | 60 | no |
| `insideDayNarrowRange4` | Inside Day and Narrow Range 4 | none | 4 | no |
| `kaseDevstop` | Kase DevStop | window 20 (2 to 500, whole); multiple 1 (0.1 to 10) | 21 | no |
| `macdDivergence` | MACD Divergence | sideCount 5 (1 to 500, whole); windowSize 150 (1 to 500, whole) | 80 | no |
| `narrowRange4` | Narrow Range 4 | none | 4 | no |
| `narrowRange7` | Narrow Range 7 | none | 7 | no |
| `openingRangeBreakout` | Opening Range Breakout | none | 2 | no |
| `pocketPivot` | Pocket Pivot | lookback 10 (1 to 500, whole); closeBand 1.05 (0.1 to 10) | 12 | yes |
| `rBreaker` | R-Breaker | breakShare 0.25 (0.1 to 10); reverseWeight 1.07 (0.1 to 10); reverseShare 0.07 (0.01 to 10) | 2 | no |
| `rsi2Strategy` | RSI 2 Strategy | rsiPeriod 2 (2 to 500, whole); trendLength 200 (2 to 500, whole); threshold 10 (1 to 50) | 200 | no |
| `rsiDivergence` | RSI Divergence | strengthPeriod 14 (2 to 500, whole); sideCount 5 (1 to 50, whole); windowSize 150 (10 to 500, whole) | 60 | no |
| `safezoneStop` | SafeZone Stop | penetrationLength 10 (2 to 500, whole); multiplier 2 (0.1 to 10) | 11 | no |
| `tdSequential` | TD Sequential | lag 4 (1 to 50, whole) | 5 | no |
| `trendlineBreakout` | Trendline Breakout | sideCount 5 (1 to 50, whole); lookBack 150 (10 to 500, whole) | 11 | no |
| `tripleScreenTradingSystem` | Triple Screen Trading System | stochasticPeriod 14 (2 to 500, whole) | 240 | no |
| `turtleSoup` | Turtle Soup | channelLength 20 (2 to 500, whole); lookBack 60 (1 to 500, whole) | 24 | no |
| `volatilityBreakout` | Volatility Breakout | rangeShare 0.5 (0.1 to 10) | 2 | no |
| `weinsteinStageAnalysis` | Weinstein Stage Analysis | averagePeriod 69 (2 to 500, whole); slopeLag 3 (1 to 50, whole); flatBand 0.005 (0.0001 to 0.1) | 72 | no |
| `wideRange7` | Wide Range 7 | length 7 (2 to 500, whole) | 7 | no |
| `wilderReactionTrendSystem` | Wilder Reaction Trend System | none | 2 | no |
| `wilderVolatilitySystem` | Wilder Volatility System | averagePeriod 7 (2 to 500, whole); factor 3 (0.1 to 10) | 20 | no |
| `williamsFractals` | Williams Fractals | sideCount 2 (1 to 50, whole) | 5 | no |
