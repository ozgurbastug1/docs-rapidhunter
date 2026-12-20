# Grafik Göstergeleri Referansı

Düğümün grafik göstergeleri listesinden üretilmiştir.

Her satır, bir [grafik metriğinde](027-chart-metrics.md) adlandırabileceğiniz bir göstergedir. Gösterge sütunu, `"indicator"` içine yazdığınız şeydir. Ayarlar sütunu her ayarı, varsayılanını ve bir profilin `"params"` içinde ona verebileceği aralığı listeler. Tam sayı işaretli bir ayar yalnızca tam sayı alır. Mum sütunu, göstergenin bir değer vermeden önce seçilen uzunlukta varsayılan ayarlarında kaç muma ihtiyaç duyduğunu gösterir; bir ayarı değiştirmek bu sayıyı değiştirir. Hacim sütunu, göstergenin bir mumun hacmini okuyup okumadığını söyler. Bu hacim, çiftin o mumdaki haliyle son 24 saatlik işlem hacmidir.

Her gösterge `value` çıktısını verir, `mesaAdaptiveMovingAverage` ayrıca onu izleyen daha yavaş çizgi olan `fama` çıktısını da verir. Bir formasyon göründüğü yerde 1, görünmediği yerde 0 verir. Birkaçı formasyonun düşüş biçimi için -1 verir.

`hullMovingAverage` ve `exponentialHullMovingAverage`, Hull yönteminin yaptığı gibi iki iç uzunluğunu `period` değerinden alır: yarısı ve karekökü, ikisi de aşağı yuvarlanarak.

Çoğu gösterge her mum uzunluğunda işler. Birkaçı uzunluğun kendisini okur:

- `historicalVolatility`, `parkinsonVolatility` ve `rollingSharpeRatio` değerlerini okudukları mumların bir yıllık ölçeğine çevirir.
- `previousDayHighAndLow` ve pivot göstergeleri (`camarillaPivotPoints`, `centralPivotRange`, `demarkPivotPoints`, `fibonacciPivotPoints`, `woodiePivotPoints`) bir önceki UTC gününü okur. Bir günlük ya da daha kısa mumlarda, bir önceki günün tamamı geçmişte olduğunda işler. Bu yüzden platformun 8 saat tuttuğu `1m` mumlarda değer vermezler.
- `dualThrust`, `openingRangeBreakout`, `rBreaker` ve `volatilityBreakout` mumları UTC günlerine gruplar, bu yüzden onlar da bir günlük ya da daha kısa mumlarda işler.
- `tripleScreenTradingSystem` üç adet 4 saatlik mumu her bir 12 saatlik çubuğa birleştirir, bu yüzden yalnızca `4h` mumlarda değer verir.

## Trend

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `accumulativeSwingIndex` | Accumulative Swing Index | limitWindow 100 (1 ile 500 arası, tam sayı) | 3 | hayır |
| `adaptiveLaguerreFilter` | Adaptive Laguerre Filter | window 20 (1 ile 500 arası, tam sayı); gammaWindow 5 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `ahrensMovingAverage` | Ahrens Moving Average | period 9 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `alphatrend` | AlphaTrend | atrPeriod 14 (1 ile 500 arası, tam sayı); rsiPeriod 14 (2 ile 500 arası, tam sayı); coefficient 1 (0.1 ile 10 arası) | 30 | hayır |
| `arnaudLegouxMovingAverage` | Arnaud Legoux Moving Average | window 9 (2 ile 500 arası, tam sayı); offset 0.85 (0.1 ile 1 arası); sigma 6 (0.1 ile 10 arası) | 9 | hayır |
| `aroonIndicator` | Aroon Indicator | period 25 (2 ile 500 arası, tam sayı) | 26 | hayır |
| `averageDirectionalIndex` | Average Directional Index | period 14 (2 ile 500 arası, tam sayı) | 28 | hayır |
| `averageDirectionalMovementRating` | Average Directional Movement Index Rating | period 14 (2 ile 500 arası, tam sayı); lookback 13 (1 ile 500 arası, tam sayı) | 41 | hayır |
| `averagePrice` | Average Price | yok | 1 | hayır |
| `bullAndBearIndex` | Bull and Bear Index | yok | 24 | hayır |
| `butterworthFilter` | Butterworth Filter | period 20 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `chopZone` | Chop Zone | emaLength 34 (1 ile 500 arası, tam sayı); rangeLength 30 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `commoditySelectionIndex` | Commodity Selection Index | yok | 50 | hayır |
| `coralTrend` | Coral Trend | period 21 (1 ile 500 arası, tam sayı); volumeFactor 0.4 (0.1 ile 1 arası) | 40 | hayır |
| `correlationTrendIndicator` | Correlation Trend Indicator | period 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `deviationScaledMovingAverage` | Deviation Scaled Moving Average | period 40 (2 ile 500 arası, tam sayı); rmsWindow 50 (2 ile 500 arası, tam sayı) | 150 | hayır |
| `directionalMovementIndex` | Directional Movement Index | period 14 (2 ile 500 arası, tam sayı) | 15 | hayır |
| `displacedMovingAverage` | Displaced Moving Average | period 3 (1 ile 500 arası, tam sayı); shift 3 (1 ile 500 arası, tam sayı) | 6 | hayır |
| `doubleExponentialMovingAverage` | Double Exponential Moving Average | period 21 (2 ile 500 arası, tam sayı) | 41 | hayır |
| `dowTheoryTrend` | Dow Theory Trend | span 5 (1 ile 20 arası, tam sayı); window 120 (10 ile 500 arası, tam sayı) | 11 | hayır |
| `ehlersDecycler` | Ehlers Decycler | period 125 (4 ile 500 arası, tam sayı) | 200 | hayır |
| `ehlersErrorCorrectingEma` | Ehlers Error Correcting EMA | period 20 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `ehlersGaussianFilter` | Ehlers Gaussian Filter | period 20 (2 ile 500 arası, tam sayı); passes 4 (1 ile 10 arası, tam sayı) | 2 | hayır |
| `ehlersHannFilter` | Ehlers Hann Window Filter | length 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `ehlersInstantaneousTrendline` | Ehlers Instantaneous Trendline | alpha 0.07 (0.01 ile 0.5 arası) | 150 | hayır |
| `ehlersRecursiveMedianFilter` | Ehlers Recursive Median Filter | period 12 (6 ile 500 arası, tam sayı) | 5 | hayır |
| `ehlersSuperSmoother` | Ehlers Super Smoother | period 10 (2 ile 500 arası, tam sayı) | 3 | hayır |
| `ehlersTrendflex` | Ehlers Trendflex | period 20 (4 ile 500 arası, tam sayı) | 100 | hayır |
| `ehlersUltimateSmoother` | Ehlers Ultimate Smoother | period 20 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `elasticVolumeWeightedMovingAverage` | Elastic Volume Weighted Moving Average | period 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `exponentialHullMovingAverage` | Exponential Hull Moving Average | period 20 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `fibonacciMovingAverages` | Fibonacci Moving Averages | yok | 300 | hayır |
| `fractalAdaptiveMovingAverage` | Fractal Adaptive Moving Average | period 16 (2 ile 500 arası, tam sayı) | 32 | hayır |
| `gannHiloActivator` | Gann HiLo Activator | period 3 (1 ile 500 arası, tam sayı) | 10 | hayır |
| `gatorOscillator` | Gator Oscillator | jawPeriod 13 (2 ile 500 arası, tam sayı); teethPeriod 8 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `geometricMovingAverage` | Geometric Moving Average | length 20 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `guppyMultipleMovingAverage` | Guppy Multiple Moving Average | yok | 120 | hayır |
| `halftrend` | HalfTrend | yok | 30 | hayır |
| `heikinAshi` | Heikin-Ashi | yok | 20 | hayır |
| `heikinAshiSmoothed` | Smoothed Heikin Ashi | smoothLength 10 (1 ile 500 arası, tam sayı) | 40 | hayır |
| `hilbertTransformTrendMode` | Hilbert Transform Trend vs Cycle Mode | alpha 0.07 (0.01 ile 0.5 arası); trendRun 15 (1 ile 500 arası, tam sayı) | 150 | hayır |
| `holtLinearTrend` | Holt Linear Trend Smoothing | alpha 0.2 (0.01 ile 1 arası); beta 0.1 (0.01 ile 1 arası) | 2 | hayır |
| `hullMovingAverage` | Hull Moving Average | period 20 (2 ile 500 arası, tam sayı) | 23 | hayır |
| `inertiaIndicator` | Inertia | period 10 (2 ile 500 arası, tam sayı); smooth 14 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `kagiTrend` | Kagi Trend | reversal 0.04 (0.001 ile 0.5 arası) | 2 | hayır |
| `kalmanFilterTrend` | Kalman Filter Trend Line | motionNoise 0.000001 (1e-7 ile 0.00001 arası); measureNoise 0.0001 (0.00001 ile 0.001 arası) | 2 | hayır |
| `kaufmanAdaptiveMovingAverage` | Kaufman Adaptive Moving Average | period 10 (2 ile 500 arası, tam sayı); slowPeriod 30 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `kaufmanEfficiencyRatio` | Kaufman Efficiency Ratio | period 10 (1 ile 500 arası, tam sayı) | 11 | hayır |
| `laguerreFilter` | Laguerre Filter | gamma 0.8 (0.1 ile 0.99 arası) | 40 | hayır |
| `leastSquaresMovingAverage` | Least Squares Moving Average | period 25 (2 ile 500 arası, tam sayı) | 25 | hayır |
| `linearRegressionAngle` | Linear Regression Angle | period 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `linearRegressionIntercept` | Linear Regression Intercept | period 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `linearRegressionSlope` | Linear Regression Slope | period 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `mcginleyDynamic` | McGinley Dynamic | period 14 (1 ile 500 arası, tam sayı) | 100 | hayır |
| `medianPrice` | Median Price | yok | 1 | hayır |
| `mesaAdaptiveMovingAverage` | MESA Adaptive Moving Average | fastLimit 0.5 (0.05 ile 1 arası); slowLimit 0.05 (0.005 ile 0.5 arası) | 100 | hayır |
| `midpointOfCloses` | Midpoint over Period | period 14 (1 ile 500 arası, tam sayı) | 14 | hayır |
| `movingAverageSlope` | Moving Average Slope | period 20 (1 ile 500 arası, tam sayı); lag 5 (1 ile 500 arası, tam sayı) | 25 | hayır |
| `movingMedian` | Moving Median | windowSize 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `nickRypockTrailingReverse` | Nick Rypock Trailing Reverse | distance 0.02 (0.002 ile 0.2 arası) | 10 | hayır |
| `optimizedTrendTracker` | Optimized Trend Tracker | stopPercent 1.4 (0.1 ile 10 arası); cmoPeriod 9 (1 ile 500 arası, tam sayı) | 30 | hayır |
| `parabolicSar` | Parabolic SAR | step 0.02 (0.001 ile 0.5 arası); maxStep 0.2 (0.01 ile 1 arası) | 2 | hayır |
| `piCycleTopIndicator` | Pi Cycle Top Indicator | shortCount 111 (1 ile 500 arası, tam sayı); longCount 350 (1 ile 500 arası, tam sayı) | 350 | hayır |
| `pointAndFigureTrend` | Point and Figure Trend | boxFraction 0.01 (0.001 ile 0.1 arası); reversal 3 (1 ile 500 arası, tam sayı) | 2 | hayır |
| `polarizedFractalEfficiency` | Polarized Fractal Efficiency | period 10 (2 ile 500 arası, tam sayı); smoothLength 5 (1 ile 500 arası, tam sayı) | 40 | hayır |
| `rSquared` | R-Squared | period 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `randomWalkIndex` | Random Walk Index | span 8 (2 ile 500 arası, tam sayı) | 9 | hayır |
| `rangeActionVerificationIndex` | Range Action Verification Index | fastLength 7 (1 ile 500 arası, tam sayı); slowLength 65 (2 ile 500 arası, tam sayı) | 65 | hayır |
| `rangeBars` | Range Bars | atrPeriod 14 (1 ile 500 arası, tam sayı) | 30 | hayır |
| `rangeFilter` | Range Filter | period 100 (1 ile 500 arası, tam sayı); multiplier 2.618 (0.1 ile 10 arası) | 200 | hayır |
| `regularizedExponentialMovingAverage` | Regularized Exponential Moving Average | period 20 (1 ile 500 arası, tam sayı); lambda 0.5 (0.1 ile 5 arası) | 60 | hayır |
| `renkoTrend` | Renko Trend | atrPeriod 14 (1 ile 500 arası, tam sayı) | 15 | hayır |
| `sineWeightedMovingAverage` | Sine Weighted Moving Average | period 21 (1 ile 500 arası, tam sayı) | 21 | hayır |
| `smoothedMovingAverage` | Smoothed Moving Average | period 14 (1 ile 500 arası, tam sayı) | 100 | hayır |
| `spearmanRankCorrelation` | Spearman Rank Correlation | period 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `supertrend` | Supertrend | period 10 (1 ile 500 arası, tam sayı); multiplier 3 (0.1 ile 10 arası) | 60 | hayır |
| `symmetricallyWeightedMovingAverage` | Symmetrically Weighted Moving Average | yok | 4 | hayır |
| `threeLineBreak` | Three Line Break | yok | 2 | hayır |
| `tillsonT3MovingAverage` | Tillson T3 Moving Average | period 5 (1 ile 500 arası, tam sayı); factor 0.7 (0.1 ile 10 arası) | 30 | hayır |
| `timeSeriesForecast` | Time Series Forecast | period 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `timeWeightedAveragePrice` | Time Weighted Average Price | window 20 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `trendDetectionIndex` | Trend Detection Index | period 20 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `trendIntensityIndex` | Trend Intensity Index | span 30 (1 ile 500 arası, tam sayı); lookback 60 (2 ile 500 arası, tam sayı) | 89 | hayır |
| `trendMagic` | Trend Magic | cciLength 20 (2 ile 500 arası, tam sayı); atrLength 5 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `triangularMovingAverage` | Triangular Moving Average | firstLength 10 (1 ile 500 arası, tam sayı); secondLength 11 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `tripleExponentialMovingAverage` | Triple Exponential Moving Average | period 21 (1 ile 500 arası, tam sayı) | 63 | hayır |
| `twoYearMaMultiplier` | 2-Year MA Multiplier | period 240 (2 ile 500 arası, tam sayı) | 240 | hayır |
| `typicalPrice` | Typical Price | yok | 1 | hayır |
| `variableIndexDynamicAverage` | Variable Index Dynamic Average | momentumLength 9 (1 ile 500 arası, tam sayı); period 20 (1 ile 500 arası, tam sayı) | 100 | hayır |
| `verticalHorizontalFilter` | Vertical Horizontal Filter | period 28 (2 ile 500 arası, tam sayı) | 29 | hayır |
| `volumeAdjustedMovingAverage` | Volume Adjusted Moving Average | weightUnits 20 (1 ile 500 arası, tam sayı); averageWindow 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `volumeWeightedMovingAverage` | Volume Weighted Moving Average | period 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `vortexIndicator` | Vortex Indicator | period 14 (1 ile 500 arası, tam sayı) | 15 | hayır |
| `weightedClosePrice` | Weighted Close Price | yok | 1 | hayır |
| `weightedMovingAverage` | Weighted Moving Average | period 20 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `williamsAlligator` | Williams Alligator | lipsPeriod 5 (1 ile 500 arası, tam sayı); lipsShift 3 (0 ile 500 arası, tam sayı); jawPeriod 13 (1 ile 500 arası, tam sayı); jawShift 8 (0 ile 500 arası, tam sayı) | 80 | hayır |
| `zeroLagExponentialMovingAverage` | Zero Lag Exponential Moving Average | period 20 (1 ile 500 arası, tam sayı); lag 9 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `zigzagIndicator` | ZigZag Indicator | turn 0.05 (0.01 ile 0.5 arası) | 2 | hayır |

## Momentum

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `arBrIndicator` | AR and BR Indicator | period 26 (1 ile 500 arası, tam sayı) | 26 | hayır |
| `autocorrelationOfReturns` | Autocorrelation of Returns | count 20 (2 ile 500 arası, tam sayı) | 22 | hayır |
| `balanceOfPower` | Balance of Power | period 14 (1 ile 500 arası, tam sayı) | 14 | hayır |
| `centerOfGravityOscillator` | Center of Gravity Oscillator | window 10 (2 ile 500 arası, tam sayı) | 10 | hayır |
| `chandeForecastOscillator` | Chande Forecast Oscillator | span 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `closeLocationValue` | Close Location Value | yok | 1 | hayır |
| `connorsRsi` | Connors RSI | shortPeriod 3 (1 ile 500 arası, tam sayı); streakPeriod 2 (1 ile 500 arası, tam sayı); rankLength 100 (1 ile 500 arası, tam sayı) | 102 | hayır |
| `coppockCurve` | Coppock Curve | longSpan 14 (1 ile 500 arası, tam sayı); shortSpan 11 (1 ile 500 arası, tam sayı); smoothing 10 (1 ile 500 arası, tam sayı) | 24 | hayır |
| `crIndicator` | CR Energy Indicator | period 26 (1 ile 500 arası, tam sayı) | 27 | hayır |
| `cumulativeRsi` | Cumulative RSI | period 2 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `decyclerOscillator` | Decycler Oscillator | fastCutoff 100 (2 ile 500 arası, tam sayı); slowCutoff 125 (2 ile 500 arası, tam sayı) | 250 | hayır |
| `demarkerIndicator` | DeMarker Indicator | period 14 (1 ile 500 arası, tam sayı) | 15 | hayır |
| `derivativeOscillator` | Derivative Oscillator | rsiPeriod 14 (1 ile 500 arası, tam sayı); firstSmoothing 5 (1 ile 500 arası, tam sayı); secondSmoothing 3 (1 ile 500 arası, tam sayı); baseLength 9 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `detrendedPriceOscillator` | Detrended Price Oscillator | period 20 (1 ile 500 arası, tam sayı); shift 11 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `directionalTrendIndex` | Directional Trend Index | firstLength 14 (1 ile 500 arası, tam sayı); secondLength 10 (1 ile 500 arası, tam sayı); thirdLength 5 (1 ile 500 arası, tam sayı) | 50 | hayır |
| `doubleSmoothedStochastic` | Double Smoothed Stochastic | period 13 (2 ile 200 arası, tam sayı); smooth 8 (1 ile 200 arası, tam sayı) | 39 | hayır |
| `dynamicMomentumIndex` | Dynamic Momentum Index | baseLength 14 (2 ile 200 arası, tam sayı); minLength 5 (1 ile 100 arası, tam sayı); maxLength 30 (14 ile 500 arası, tam sayı) | 31 | hayır |
| `ehlersAdaptiveRsi` | Ehlers Adaptive RSI | minLength 3 (1 ile 100 arası, tam sayı); maxLength 25 (2 ile 100 arası, tam sayı) | 60 | hayır |
| `ehlersBandpassFilter` | Ehlers Bandpass Filter | period 20 (2 ile 200 arası, tam sayı); bandwidth 0.3 (0.01 ile 1 arası) | 150 | hayır |
| `ehlersCorrelationCycle` | Ehlers Correlation Cycle | period 20 (3 ile 200 arası, tam sayı) | 20 | hayır |
| `ehlersCyberCycle` | Ehlers Cyber Cycle | alpha 0.07 (0.001 ile 0.5 arası) | 150 | hayır |
| `ehlersHighPassFilter` | Ehlers High-Pass Filter | period 48 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `ehlersLeadingIndicator` | Ehlers Leading Indicator | yok | 40 | hayır |
| `ehlersMesaStochastic` | Ehlers MESA Stochastic | highPassPeriod 48 (4 ile 500 arası, tam sayı); smoothPeriod 10 (2 ile 200 arası, tam sayı); window 20 (2 ile 500 arası, tam sayı) | 150 | hayır |
| `ehlersReflex` | Ehlers Reflex | period 10 (2 ile 200 arası, tam sayı); lookback 20 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `ehlersRoofingFilter` | Ehlers Roofing Filter | highPeriod 48 (2 ile 500 arası, tam sayı); smoothPeriod 10 (2 ile 200 arası, tam sayı) | 120 | hayır |
| `ehlersSuperPassbandFilter` | Ehlers Super Passband Filter | fastPeriod 40 (2 ile 500 arası, tam sayı); slowPeriod 60 (2 ile 500 arası, tam sayı); bandWindow 50 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `ehlersTruncatedBandpass` | Ehlers Truncated Bandpass Filter | windowSize 10 (3 ile 500 arası, tam sayı); cyclePeriod 20 (2 ile 500 arası, tam sayı); bandwidth 0.1 (0.01 ile 1 arası) | 10 | hayır |
| `ehlersUniversalOscillator` | Ehlers Universal Oscillator | band 20 (4 ile 200 arası, tam sayı) | 300 | hayır |
| `elderRayIndex` | Elder-Ray Index | period 13 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `empiricalModeDecomposition` | Empirical Mode Decomposition | period 20 (2 ile 500 arası, tam sayı); window 50 (2 ile 500 arası, tam sayı); lineFraction 0.1 (0.01 ile 1 arası) | 60 | hayır |
| `ergodicCandlestickOscillator` | Ergodic Candlestick Oscillator | longPeriod 32 (2 ile 500 arası, tam sayı); shortPeriod 12 (2 ile 500 arası, tam sayı) | 43 | hayır |
| `evenBetterSinewave` | Even Better Sinewave | highPassLength 40 (8 ile 500 arası, tam sayı); smootherPeriod 10 (2 ile 100 arası, tam sayı) | 60 | hayır |
| `fisherTransform` | Fisher Transform | window 10 (2 ile 500 arası, tam sayı) | 30 | hayır |
| `hilbertDominantCyclePeriod` | Hilbert Transform Dominant Cycle Period | yok | 60 | hayır |
| `hilbertDominantCyclePhase` | Hilbert Transform Dominant Cycle Phase | yok | 60 | hayır |
| `hilbertPhasorComponents` | Hilbert Transform Phasor Components | yok | 60 | hayır |
| `internalBarStrength` | Internal Bar Strength | yok | 1 | hayır |
| `intradayMomentumIndex` | Intraday Momentum Index | window 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `kdjIndicator` | KDJ Indicator | period 9 (2 ile 500 arası, tam sayı) | 30 | hayır |
| `knowSureThing` | Know Sure Thing | yok | 45 | hayır |
| `laguerreRsi` | Laguerre RSI | gamma 0.5 (0.1 ile 0.99 arası) | 60 | hayır |
| `mesaSineWave` | MESA Sine Wave | yok | 100 | hayır |
| `momentumPinball` | Momentum Pinball | period 3 (2 ile 100 arası, tam sayı) | 12 | hayır |
| `noiseEliminationTechnology` | Noise Elimination Technology | period 10 (2 ile 500 arası, tam sayı) | 40 | hayır |
| `prettyGoodOscillator` | Pretty Good Oscillator | length 14 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `priceMomentumOscillator` | Price Momentum Oscillator | smoothLength 35 (2 ile 500 arası, tam sayı); lineLength 20 (2 ile 500 arası, tam sayı) | 150 | hayır |
| `priceZoneOscillator` | Price Zone Oscillator | length 14 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `pringSpecialK` | Pring's Special K | yok | 130 | hayır |
| `psychologicalLine` | Psychological Line | window 12 (1 ile 500 arası, tam sayı) | 13 | hayır |
| `qstickIndicator` | QStick | period 8 (1 ile 500 arası, tam sayı) | 8 | hayır |
| `quantitativeQualitativeEstimation` | Quantitative Qualitative Estimation | bandMultiplier 4.236 (0.1 ile 10 arası) | 150 | hayır |
| `rainbowOscillator` | Rainbow Oscillator | yok | 11 | hayır |
| `rangeExpansionIndex` | Range Expansion Index | span 8 (1 ile 500 arası, tam sayı) | 10 | hayır |
| `relativeMomentumIndex` | Relative Momentum Index | momentum 5 (1 ile 500 arası, tam sayı); period 14 (1 ile 500 arası, tam sayı) | 19 | hayır |
| `relativeVigorIndex` | Relative Vigor Index | window 10 (1 ile 500 arası, tam sayı) | 13 | hayır |
| `reverseEmaIndicator` | Reverse EMA Indicator | alpha 0.1 (0.01 ile 0.5 arası) | 200 | hayır |
| `reverseEngineeredRsi` | Reverse Engineered RSI | period 14 (2 ile 500 arası, tam sayı); target 50 (1 ile 99 arası, tam sayı) | 29 | hayır |
| `rsiBollingerBands` | Bollinger Bands on RSI | period 14 (2 ile 500 arası, tam sayı); bandCount 20 (2 ile 500 arası, tam sayı); deviations 2 (0.1 ile 10 arası) | 34 | hayır |
| `schaffTrendCycle` | Schaff Trend Cycle | fastLength 23 (1 ile 500 arası, tam sayı); slowLength 50 (1 ile 500 arası, tam sayı); cycle 10 (1 ile 500 arası, tam sayı); smooth 0.5 (0.01 ile 1 arası) | 150 | hayır |
| `sentimentZoneOscillator` | Sentiment Zone Oscillator | period 14 (1 ile 500 arası, tam sayı) | 41 | hayır |
| `slowStochastic` | Slow Stochastic | period 14 (2 ile 500 arası, tam sayı); smoothing 3 (1 ile 500 arası, tam sayı) | 40 | hayır |
| `smiErgodicIndicator` | SMI Ergodic Indicator | firstSmoothing 5 (1 ile 500 arası, tam sayı); secondSmoothing 20 (1 ile 500 arası, tam sayı); signalSmoothing 5 (1 ile 500 arası, tam sayı) | 100 | hayır |
| `smoothedRateOfChange` | Smoothed Rate of Change | emaPeriod 13 (1 ile 500 arası, tam sayı); lagPeriod 21 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `squeezeMomentumIndicator` | Squeeze Momentum Indicator | period 20 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `stochasticMomentumIndex` | Stochastic Momentum Index | window 10 (2 ile 500 arası, tam sayı); smoothing 3 (1 ile 500 arası, tam sayı) | 40 | hayır |
| `stochasticRsi` | Stochastic RSI | period 14 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `swingIndex` | Swing Index | yok | 2 | hayır |
| `tradersDynamicIndex` | Traders Dynamic Index | rsiPeriod 13 (2 ile 500 arası, tam sayı); priceLength 2 (1 ile 500 arası, tam sayı); signalLength 7 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `trendContinuationFactor` | Trend Continuation Factor | window 35 (1 ile 500 arası, tam sayı) | 36 | hayır |
| `trendTriggerFactor` | Trend Trigger Factor | span 15 (1 ile 500 arası, tam sayı) | 30 | hayır |
| `trix` | TRIX | period 15 (1 ile 500 arası, tam sayı) | 47 | hayır |
| `trueStrengthIndex` | True Strength Index | firstSmoothing 25 (1 ile 500 arası, tam sayı); secondSmoothing 13 (1 ile 500 arası, tam sayı) | 100 | hayır |
| `ultimateOscillator` | Ultimate Oscillator | shortPeriod 7 (1 ile 500 arası, tam sayı); mediumPeriod 14 (1 ile 500 arası, tam sayı); longPeriod 28 (1 ile 500 arası, tam sayı) | 29 | hayır |
| `upDownStreak` | Up and Down Streak | yok | 2 | hayır |
| `vossPredictiveFilter` | Voss Predictive Filter | period 20 (2 ile 500 arası, tam sayı); bandwidth 0.25 (0.05 ile 1 arası) | 150 | hayır |
| `wavetrendOscillator` | WaveTrend Oscillator | channelLength 10 (1 ile 500 arası, tam sayı); waveLength 21 (1 ile 500 arası, tam sayı); channelScale 0.015 (0.001 ile 0.1 arası) | 120 | hayır |
| `williamsAccumulationDistribution` | Williams Accumulation Distribution | changeLength 20 (1 ile 500 arası, tam sayı) | 21 | hayır |
| `zeroLagMacd` | Zero Lag MACD | fastLength 12 (1 ile 500 arası, tam sayı); slowLength 26 (1 ile 500 arası, tam sayı); signalLength 9 (1 ile 500 arası, tam sayı) | 50 | hayır |

## Volatilite

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `bollingerBandwidthPercentile` | Bollinger Bandwidth Percentile | bandLength 20 (2 ile 500 arası, tam sayı); deviations 2 (0.1 ile 10 arası); rankLength 252 (2 ile 500 arası, tam sayı) | 271 | hayır |
| `chaikinVolatility` | Chaikin Volatility | span 10 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `downsideDeviation` | Downside Deviation | length 20 (2 ile 500 arası, tam sayı) | 21 | hayır |
| `elderMarketThermometer` | Elder's Market Thermometer | length 22 (2 ile 500 arası, tam sayı) | 23 | hayır |
| `ewmaVolatility` | EWMA Volatility | decay 0.94 (0.5 ile 0.999 arası) | 101 | hayır |
| `expectedShortfall` | Expected Shortfall | window 100 (20 ile 500 arası, tam sayı) | 101 | hayır |
| `fractalDimensionIndex` | Fractal Dimension Index | lookback 30 (3 ile 500 arası, tam sayı) | 30 | hayır |
| `gainToPainRatio` | Gain to Pain Ratio | window 100 (20 ile 500 arası, tam sayı) | 101 | hayır |
| `garchVolatility` | GARCH Volatility | alpha 0.1 (0.01 ile 0.99 arası); beta 0.85 (0.01 ile 0.99 arası) | 101 | hayır |
| `garmanKlassVolatility` | Garman-Klass Volatility | window 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `gopalakrishnanRangeIndex` | Gopalakrishnan Range Index | window 5 (2 ile 500 arası, tam sayı) | 5 | hayır |
| `historicalValueAtRisk` | Historical Value at Risk | window 100 (20 ile 500 arası, tam sayı) | 101 | hayır |
| `historicalVolatility` | Historical Volatility | lookback 20 (2 ile 500 arası, tam sayı) | 21 | hayır |
| `historicalVolatilityRatio` | Historical Volatility Ratio | longWindow 100 (10 ile 500 arası, tam sayı) | 101 | hayır |
| `hurstExponent` | Hurst Exponent | window 100 (20 ile 500 arası, tam sayı) | 101 | hayır |
| `kurtosisOfReturns` | Kurtosis of Returns | lookback 30 (5 ile 500 arası, tam sayı) | 31 | hayır |
| `massIndex` | Mass Index | emaLength 9 (2 ile 100 arası, tam sayı); sumLength 25 (1 ile 500 arası, tam sayı) | 60 | hayır |
| `meanAbsoluteDeviation` | Mean Absolute Deviation | window 20 (3 ile 500 arası, tam sayı) | 20 | hayır |
| `meanReversionHalfLife` | Mean Reversion Half-Life | pairCount 100 (10 ile 500 arası, tam sayı) | 101 | hayır |
| `medianAbsoluteDeviation` | Median Absolute Deviation | window 20 (3 ile 500 arası, tam sayı) | 20 | hayır |
| `parkinsonVolatility` | Parkinson Volatility | span 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `relativeVolatilityIndex` | Relative Volatility Index | deviationLength 10 (2 ile 200 arası, tam sayı); smoothLength 14 (2 ile 200 arası, tam sayı) | 23 | hayır |
| `rogersSatchellVolatility` | Rogers-Satchell Volatility | window 20 (3 ile 500 arası, tam sayı) | 20 | hayır |
| `rollingCalmarRatio` | Rolling Calmar Ratio | window 100 (5 ile 500 arası, tam sayı) | 100 | hayır |
| `rollingMaximumDrawdown` | Rolling Maximum Drawdown | window 100 (5 ile 500 arası, tam sayı) | 100 | hayır |
| `rollingSharpeRatio` | Rolling Sharpe Ratio | window 30 (3 ile 500 arası, tam sayı) | 31 | hayır |
| `rollingSortinoRatio` | Rolling Sortino Ratio | window 30 (3 ile 500 arası, tam sayı) | 31 | hayır |
| `shannonEntropyOfReturns` | Shannon Entropy of Returns | window 50 (5 ile 500 arası, tam sayı) | 51 | hayır |
| `skewnessOfReturns` | Skewness of Returns | window 30 (3 ile 500 arası, tam sayı) | 31 | hayır |
| `standardErrorOfRegression` | Standard Error of Regression | window 21 (3 ile 500 arası, tam sayı) | 21 | hayır |
| `trueRange` | True Range | yok | 2 | hayır |
| `ulcerIndex` | Ulcer Index | period 14 (2 ile 500 arası, tam sayı) | 27 | hayır |
| `varianceRatio` | Variance Ratio | returnCount 100 (10 ile 500 arası, tam sayı); holdCount 5 (2 ile 50 arası, tam sayı) | 101 | hayır |
| `volatilityRatio` | Volatility Ratio | period 14 (2 ile 500 arası, tam sayı) | 16 | hayır |
| `williamsVixFix` | Williams VIX Fix | period 22 (2 ile 500 arası, tam sayı) | 22 | hayır |
| `yangZhangVolatility` | Yang-Zhang Volatility | period 20 (2 ile 500 arası, tam sayı) | 21 | hayır |

## Bantlar ve kanallar

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `accelerationBands` | Acceleration Bands | period 20 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `andrewsPitchfork` | Andrews' Pitchfork | sideCount 5 (1 ile 50 arası, tam sayı); lookBack 150 (10 ile 500 arası, tam sayı) | 11 | hayır |
| `camarillaPivotPoints` | Camarilla Pivot Points | yok | 6 | hayır |
| `centralPivotRange` | Central Pivot Range | yok | 6 | hayır |
| `darvasBox` | Darvas Box | quietCandles 3 (1 ile 20 arası, tam sayı) | 8 | hayır |
| `demarkPivotPoints` | DeMark Pivot Points | yok | 6 | hayır |
| `ehlersUltimateBands` | Ehlers Ultimate Bands | period 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `fibonacciPivotPoints` | Fibonacci Pivot Points | yok | 6 | hayır |
| `fractalChaosBands` | Fractal Chaos Bands | yok | 5 | hayır |
| `gannSquareOfNine` | Gann Square of Nine | lookback 55 (2 ile 500 arası, tam sayı) | 55 | hayır |
| `hurstBands` | Hurst Bands | period 20 (1 ile 500 arası, tam sayı) | 20 | hayır |
| `linearRegressionChannel` | Linear Regression Channel | period 100 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `marketProfileTpo` | Market Profile (TPO) | span 100 (2 ile 500 arası, tam sayı); binCount 24 (2 ile 200 arası, tam sayı) | 100 | hayır |
| `murreyMathLines` | Murrey Math Lines | frame 64 (2 ile 500 arası, tam sayı) | 64 | hayır |
| `nadarayaWatsonEnvelope` | Nadaraya-Watson Envelope | bandwidth 8 (1 ile 100 arası, tam sayı); bandMultiple 3 (0.1 ile 10 arası) | 30 | hayır |
| `pivotPoints` | Pivot Points | yok | 2 | hayır |
| `previousDayHighAndLow` | Previous Day High and Low | yok | 1 | hayır |
| `projectionBands` | Projection Bands | period 14 (2 ile 500 arası, tam sayı) | 14 | hayır |
| `raffRegressionChannel` | Raff Regression Channel | period 100 (2 ile 500 arası, tam sayı) | 100 | hayır |
| `speedResistanceLines` | Speed Resistance Lines | lookBack 55 (2 ile 500 arası, tam sayı) | 2 | hayır |
| `sslChannel` | SSL Channel | period 10 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `standardErrorBands` | Standard Error Bands | period 21 (3 ile 500 arası, tam sayı); smoothing 3 (1 ile 50 arası, tam sayı); deviations 2 (0.1 ile 10 arası) | 23 | hayır |
| `supportAndResistanceLevels` | Support and Resistance Levels | side 5 (1 ile 50 arası, tam sayı); lookBack 150 (1 ile 500 arası, tam sayı) | 11 | hayır |
| `tironeLevels` | Tirone Levels | lookBack 20 (2 ile 500 arası, tam sayı) | 20 | hayır |
| `vwapBands` | VWAP Standard Deviation Bands | period 20 (2 ile 500 arası, tam sayı); deviations 2 (0.1 ile 10 arası) | 20 | evet |
| `woodiePivotPoints` | Woodie Pivot Points | yok | 6 | hayır |

## Hacim

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `accumulationDistributionLine` | Accumulation/Distribution Line | lookback 20 (1 ile 500 arası, tam sayı) | 22 | evet |
| `anchoredVwap` | Anchored VWAP | lookback 50 (1 ile 500 arası, tam sayı) | 50 | evet |
| `chaikinMoneyFlow` | Chaikin Money Flow | windowSize 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `chaikinOscillator` | Chaikin Oscillator | fastPeriod 3 (1 ile 500 arası, tam sayı); slowPeriod 10 (1 ile 500 arası, tam sayı) | 30 | evet |
| `cumulativeVolumeDelta` | Cumulative Volume Delta | yok | 2 | evet |
| `easeOfMovement` | Ease of Movement | period 14 (1 ile 500 arası, tam sayı) | 15 | evet |
| `finiteVolumeElements` | Finite Volume Elements | lookback 22 (1 ile 500 arası, tam sayı); cutoffRate 0.003 (0.0003 ile 0.03 arası) | 23 | evet |
| `forceIndex` | Force Index | period 13 (1 ile 500 arası, tam sayı) | 40 | evet |
| `intradayIntensity` | Intraday Intensity | windowSize 21 (1 ile 500 arası, tam sayı) | 21 | evet |
| `klingerVolumeOscillator` | Klinger Volume Oscillator | fastPeriod 34 (1 ile 500 arası, tam sayı); slowPeriod 55 (1 ile 500 arası, tam sayı) | 150 | evet |
| `marketFacilitationIndex` | Market Facilitation Index | yok | 2 | evet |
| `moneyFlowIndex` | Money Flow Index | period 14 (1 ile 500 arası, tam sayı) | 15 | evet |
| `negativeVolumeIndex` | Negative Volume Index | averagePeriod 255 (1 ile 500 arası, tam sayı) | 255 | evet |
| `netVolume` | Net Volume | yok | 2 | evet |
| `onBalanceVolume` | On-Balance Volume | lookback 20 (1 ile 500 arası, tam sayı) | 22 | evet |
| `percentageVolumeOscillator` | Percentage Volume Oscillator | fastPeriod 12 (1 ile 500 arası, tam sayı); slowPeriod 26 (1 ile 500 arası, tam sayı) | 60 | evet |
| `positiveVolumeIndex` | Positive Volume Index | averagePeriod 255 (1 ile 500 arası, tam sayı) | 255 | evet |
| `priceVolumeCorrelation` | Price and Volume Correlation | windowLength 20 (2 ile 500 arası, tam sayı) | 20 | evet |
| `priceVolumeTrend` | Price Volume Trend | averagePeriod 10 (1 ile 500 arası, tam sayı) | 11 | evet |
| `rollingVwap` | Rolling VWAP | windowLength 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `tradeVolumeIndex` | Trade Volume Index | minimumMove 0.001 (0.0001 ile 0.1 arası) | 2 | evet |
| `twiggsMoneyFlow` | Twiggs Money Flow | period 21 (1 ile 500 arası, tam sayı) | 22 | evet |
| `upDownVolumeRatio` | Up and Down Volume Ratio | lookback 50 (1 ile 500 arası, tam sayı) | 51 | evet |
| `volumeFlowIndicator` | Volume Flow Indicator | cutoffWindow 30 (2 ile 500 arası, tam sayı); sumWindow 130 (1 ile 500 arası, tam sayı); capFactor 2.5 (0.5 ile 10 arası); smoothing 0.5 (0.01 ile 1 arası) | 160 | evet |
| `volumeMovingAverage` | Volume Moving Average | period 20 (1 ile 500 arası, tam sayı) | 20 | evet |
| `volumeOscillator` | Volume Oscillator | fastPeriod 5 (1 ile 500 arası, tam sayı); slowPeriod 10 (1 ile 500 arası, tam sayı) | 30 | evet |
| `volumePriceConfirmationIndicator` | Volume Price Confirmation Indicator | wideWindow 50 (1 ile 500 arası, tam sayı); narrowWindow 10 (1 ile 500 arası, tam sayı) | 50 | evet |
| `volumeProfile` | Volume Profile | lookback 100 (2 ile 500 arası, tam sayı); binCount 24 (1 ile 500 arası, tam sayı) | 100 | evet |
| `volumeRateOfChange` | Volume Rate of Change | period 14 (1 ile 500 arası, tam sayı) | 15 | evet |
| `volumeRatioIndicator` | Volume Ratio | lookback 26 (1 ile 500 arası, tam sayı) | 27 | evet |
| `volumeWeightedMacd` | Volume Weighted MACD | fastPeriod 12 (1 ile 500 arası, tam sayı); slowPeriod 26 (1 ile 500 arası, tam sayı); signalPeriod 9 (1 ile 500 arası, tam sayı) | 34 | evet |
| `volumeZoneOscillator` | Volume Zone Oscillator | period 14 (1 ile 500 arası, tam sayı) | 40 | evet |
| `williamsVariableAccumulationDistribution` | Williams Variable Accumulation Distribution | lookback 24 (1 ile 500 arası, tam sayı) | 24 | evet |

## Mum formasyonları

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `aboveTheStomach` | Above the Stomach | yok | 11 | hayır |
| `advanceBlock` | Advance Block | yok | 12 | hayır |
| `bearishAbandonedBaby` | Bearish Abandoned Baby | yok | 12 | hayır |
| `bearishBeltHold` | Bearish Belt Hold | yok | 11 | hayır |
| `bearishCounterattack` | Bearish Counterattack | yok | 12 | hayır |
| `bearishEngulfing` | Bearish Engulfing | yok | 12 | hayır |
| `bearishHarami` | Bearish Harami | yok | 12 | hayır |
| `bearishHaramiCross` | Bearish Harami Cross | yok | 12 | hayır |
| `bearishKicker` | Bearish Kicker | yok | 13 | hayır |
| `belowTheStomach` | Below the Stomach | yok | 11 | hayır |
| `breakawayPattern` | Breakaway | yok | 15 | hayır |
| `bullishAbandonedBaby` | Bullish Abandoned Baby | yok | 12 | hayır |
| `bullishBeltHold` | Bullish Belt Hold | yok | 11 | hayır |
| `bullishCounterattack` | Bullish Counterattack | yok | 12 | hayır |
| `bullishEngulfing` | Bullish Engulfing | yok | 11 | hayır |
| `bullishHarami` | Bullish Harami | yok | 12 | hayır |
| `bullishHaramiCross` | Bullish Harami Cross | yok | 12 | hayır |
| `bullishKicker` | Bullish Kicker | yok | 12 | hayır |
| `closingMarubozu` | Closing Marubozu | yok | 11 | hayır |
| `concealingBabySwallow` | Concealing Baby Swallow | yok | 14 | hayır |
| `darkCloudCover` | Dark Cloud Cover | yok | 12 | hayır |
| `doji` | Doji | yok | 1 | hayır |
| `dojiStar` | Doji Star | yok | 12 | hayır |
| `downsideGapThreeMethods` | Downside Gap Three Methods | yok | 13 | hayır |
| `downsideTasukiGap` | Downside Tasuki Gap | yok | 16 | hayır |
| `dragonflyDoji` | Dragonfly Doji | yok | 11 | hayır |
| `eveningDojiStar` | Evening Doji Star | yok | 13 | hayır |
| `eveningStar` | Evening Star | yok | 13 | hayır |
| `fallingThreeMethods` | Falling Three Methods | yok | 16 | hayır |
| `fallingWindow` | Falling Window | yok | 2 | hayır |
| `gapSideBySideWhiteLines` | Side-by-Side White Lines | yok | 12 | hayır |
| `gravestoneDoji` | Gravestone Doji | yok | 11 | hayır |
| `hammer` | Hammer | yok | 12 | hayır |
| `hangingMan` | Hanging Man | yok | 12 | hayır |
| `highWaveCandle` | High-Wave Candle | yok | 1 | hayır |
| `hikkakePattern` | Hikkake Pattern | yok | 7 | hayır |
| `homingPigeon` | Homing Pigeon | yok | 12 | hayır |
| `hookReversal` | Hook Reversal | nearShare 0.25 (0.05 ile 0.5 arası) | 11 | hayır |
| `identicalThreeCrows` | Identical Three Crows | yok | 13 | hayır |
| `inNeckPattern` | In-Neck Pattern | yok | 12 | hayır |
| `insideBar` | Inside Bar | yok | 2 | hayır |
| `invertedHammer` | Inverted Hammer | yok | 11 | hayır |
| `keyReversal` | Key Reversal | yok | 11 | hayır |
| `ladderBottom` | Ladder Bottom | yok | 16 | hayır |
| `longLeggedDoji` | Long-Legged Doji | yok | 1 | hayır |
| `longLineCandle` | Long Line Candle | yok | 11 | hayır |
| `marubozu` | Marubozu | yok | 11 | hayır |
| `matHold` | Mat Hold | yok | 16 | hayır |
| `matchingLow` | Matching Low | yok | 13 | hayır |
| `meetingLines` | Meeting Lines | yok | 12 | hayır |
| `modifiedHikkakePattern` | Modified Hikkake Pattern | yok | 7 | hayır |
| `morningDojiStar` | Morning Doji Star | yok | 13 | hayır |
| `morningStar` | Morning Star | yok | 13 | hayır |
| `onNeckPattern` | On-Neck Pattern | yok | 12 | hayır |
| `outsideBar` | Outside Bar | yok | 2 | hayır |
| `piercingPattern` | Piercing Pattern | yok | 12 | hayır |
| `pinBar` | Pin Bar | yok | 11 | hayır |
| `rickshawMan` | Rickshaw Man | yok | 1 | hayır |
| `risingThreeMethods` | Rising Three Methods | yok | 16 | hayır |
| `risingWindow` | Rising Window | yok | 2 | hayır |
| `separatingLines` | Separating Lines | yok | 16 | hayır |
| `shootingStar` | Shooting Star | yok | 11 | hayır |
| `shortLineCandle` | Short Line Candle | yok | 11 | hayır |
| `smashDayPattern` | Smash Day Pattern | yok | 3 | hayır |
| `spinningTop` | Spinning Top | yok | 1 | hayır |
| `stalledPattern` | Stalled Pattern | yok | 13 | hayır |
| `stickSandwich` | Stick Sandwich | yok | 16 | hayır |
| `takuriLine` | Takuri Line | yok | 11 | hayır |
| `threeBlackCrows` | Three Black Crows | yok | 13 | hayır |
| `threeInsideDown` | Three Inside Down | yok | 13 | hayır |
| `threeInsideUp` | Three Inside Up | yok | 13 | hayır |
| `threeLineStrike` | Three-Line Strike | yok | 4 | hayır |
| `threeOutsideDown` | Three Outside Down | yok | 13 | hayır |
| `threeOutsideUp` | Three Outside Up | yok | 13 | hayır |
| `threeStarsInTheSouth` | Three Stars in the South | yok | 12 | hayır |
| `threeWhiteSoldiers` | Three White Soldiers | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `thrustingPattern` | Thrusting Pattern | trend 10 (2 ile 500 arası, tam sayı) | 12 | hayır |
| `tristarPattern` | Tristar Pattern | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `tweezerBottom` | Tweezer Bottom | trend 10 (2 ile 500 arası, tam sayı) | 11 | hayır |
| `tweezerTop` | Tweezer Top | trend 10 (2 ile 500 arası, tam sayı) | 12 | hayır |
| `twoCrows` | Two Crows | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `uniqueThreeRiverBottom` | Unique Three River Bottom | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `upsideGapThreeMethods` | Upside Gap Three Methods | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `upsideGapTwoCrows` | Upside Gap Two Crows | trend 10 (2 ile 500 arası, tam sayı) | 13 | hayır |
| `upsideTasukiGap` | Upside Tasuki Gap | trend 10 (2 ile 500 arası, tam sayı) | 16 | hayır |

## Grafik formasyonları

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `abcdPattern` | AB=CD Pattern | tolerance 0.05 (0.01 ile 0.5 arası) | 11 | hayır |
| `ascendingChannel` | Ascending Channel | span 5 (1 ile 50 arası, tam sayı); slopeGap 0.3 (0.05 ile 1 arası) | 60 | hayır |
| `ascendingTriangle` | Ascending Triangle | side 5 (1 ile 50 arası, tam sayı); flatLimit 0.01 (0.001 ile 0.1 arası); slopeLimit 0.02 (0.002 ile 0.2 arası) | 120 | hayır |
| `batPattern` | Bat Pattern | tolerance 0.05 (0.01 ile 0.5 arası) | 11 | hayır |
| `bearFlag` | Bear Flag | poleAtr 3 (0.5 ile 10 arası); flagDepth 0.5 (0.1 ile 1 arası) | 40 | hayır |
| `breakOfStructure` | Break of Structure | side 5 (1 ile 50 arası, tam sayı) | 30 | hayır |
| `broadeningFormation` | Broadening Formation | pivotRadius 5 (1 ile 50 arası, tam sayı); expansion 0.005 (0.001 ile 0.05 arası) | 130 | hayır |
| `bullFlag` | Bull Flag | poleAtr 3 (0.5 ile 10 arası); flagDepth 0.5 (0.1 ile 1 arası) | 40 | hayır |
| `bumpAndRunReversal` | Bump and Run Reversal | bumpRatio 2 (1 ile 10 arası) | 30 | hayır |
| `butterflyPattern` | Butterfly Pattern | tolerance 0.05 (0.01 ile 0.5 arası) | 11 | hayır |
| `changeOfCharacter` | Change of Character | side 5 (1 ile 50 arası, tam sayı) | 30 | hayır |
| `crabPattern` | Crab Pattern | tolerance 0.05 (0.01 ile 0.3 arası); window 150 (11 ile 500 arası, tam sayı) | 11 | hayır |
| `cupAndHandle` | Cup and Handle | rimTolerance 0.05 (0.01 ile 0.2 arası) | 60 | hayır |
| `cypherPattern` | Cypher Pattern | tolerance 0.05 (0.01 ile 0.5 arası) | 30 | hayır |
| `deadCatBounce` | Dead Cat Bounce | fallAtr 3 (0.5 ile 10 arası) | 30 | hayır |
| `descendingChannel` | Descending Channel | window 60 (20 ile 500 arası, tam sayı) | 60 | hayır |
| `descendingTriangle` | Descending Triangle | window 120 (20 ile 500 arası, tam sayı); flatLimit 0.01 (0.001 ile 0.1 arası); slopeLimit 0.02 (0.001 ile 0.1 arası) | 120 | hayır |
| `diamondBottom` | Diamond Bottom | window 150 (40 ile 500 arası, tam sayı) | 30 | hayır |
| `diamondTop` | Diamond Top | yok | 130 | hayır |
| `doubleBottom` | Double Bottom | window 150 (40 ile 500 arası, tam sayı) | 40 | hayır |
| `doubleTop` | Double Top | window 150 (40 ile 500 arası, tam sayı) | 40 | hayır |
| `fairValueGap` | Fair Value Gap | gapShare 0.001 (0.0001 ile 0.01 arası) | 3 | hayır |
| `fallingWedge` | Falling Wedge | window 120 (20 ile 500 arası, tam sayı); slopeLimit 0.02 (0.001 ile 0.1 arası) | 120 | hayır |
| `gartleyPattern` | Gartley Pattern | lookBack 150 (20 ile 500 arası, tam sayı) | 11 | hayır |
| `headAndShoulders` | Head and Shoulders | window 100 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `inverseHeadAndShoulders` | Inverse Head and Shoulders | window 150 (40 ile 500 arası, tam sayı) | 40 | hayır |
| `invertedCupAndHandle` | Inverted Cup and Handle | yok | 60 | hayır |
| `islandReversal` | Island Reversal | yok | 8 | hayır |
| `liquiditySweep` | Liquidity Sweep | lookBack 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `measuredMoveDown` | Measured Move Down | window 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `measuredMoveUp` | Measured Move Up | lookback 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `oneTwoThreeReversal` | 1-2-3 Reversal Pattern | lookback 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `orderBlock` | Order Block | moveAtr 2 (0.5 ile 10 arası) | 40 | hayır |
| `pennantPattern` | Pennant | lookback 150 (40 ile 500 arası, tam sayı) | 40 | hayır |
| `pipeBottom` | Pipe Bottom | yok | 17 | hayır |
| `pipeTop` | Pipe Top | yok | 17 | hayır |
| `premiumAndDiscountZones` | Premium and Discount Zones | lookback 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `quasimodoPattern` | Quasimodo Pattern | lookback 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `rectanglePattern` | Rectangle | tolerance 0.02 (0.001 ile 0.2 arası) | 130 | hayır |
| `risingWedge` | Rising Wedge | slopeLimit 0.02 (0.001 ile 0.5 arası) | 120 | hayır |
| `rossHook` | Ross Hook | lookback 150 (30 ile 500 arası, tam sayı) | 30 | hayır |
| `roundingBottom` | Rounding Bottom | yok | 120 | hayır |
| `roundingTop` | Rounding Top | yok | 120 | hayır |
| `sharkPattern` | Shark Pattern | tolerance 0.05 (0 ile 0.5 arası) | 11 | hayır |
| `symmetricalTriangle` | Symmetrical Triangle | slopeLimit 0.02 (0.001 ile 0.5 arası) | 120 | hayır |
| `threeDrivesPattern` | Three Drives Pattern | tolerance 0.05 (0.01 ile 0.5 arası) | 30 | hayır |
| `tripleBottom` | Triple Bottom | levelBand 0.02 (0.001 ile 0.2 arası); reboundRise 0.03 (0.001 ile 0.5 arası) | 40 | hayır |
| `tripleTop` | Triple Top | levelBand 0.02 (0.001 ile 0.2 arası); dipDrop 0.03 (0.001 ile 0.5 arası) | 40 | hayır |
| `twoBReversal` | 2B Reversal | yok | 12 | hayır |
| `vShapedReversal` | V-Shaped Reversal | minMove 0.03 (0.005 ile 0.5 arası) | 40 | hayır |
| `volatilityContractionPattern` | Volatility Contraction Pattern | minDepth 2 (0.1 ile 20 arası) | 60 | hayır |
| `wolfeWave` | Wolfe Wave | yok | 15 | hayır |
| `wyckoffSpring` | Wyckoff Spring | rangeLength 40 (5 ile 200 arası, tam sayı) | 50 | hayır |
| `wyckoffUpthrust` | Wyckoff Upthrust | rangeLength 40 (5 ile 200 arası, tam sayı) | 50 | hayır |

## Sinyaller ve kurulumlar

| Gösterge | Ad | Ayarlar | Mum | Hacim |
| --- | --- | --- | ---: | --- |
| `chandeKrollStop` | Chande Kroll Stop | period 10 (2 ile 500 arası, tam sayı); factor 1 (0.1 ile 10 arası); window 9 (1 ile 500 arası, tam sayı) | 19 | hayır |
| `doubleSevens` | Double 7s | averagePeriod 200 (2 ile 500 arası, tam sayı); window 7 (1 ile 500 arası, tam sayı) | 200 | hayır |
| `dualThrust` | Dual Thrust | dayCount 4 (1 ile 500 arası, tam sayı); upShare 0.5 (0.1 ile 10 arası); downShare 0.5 (0.1 ile 10 arası) | 5 | hayır |
| `elderImpulseSystem` | Elder Impulse System | impulseLength 13 (2 ile 500 arası, tam sayı); fastLength 12 (2 ile 500 arası, tam sayı); slowLength 26 (2 ile 500 arası, tam sayı); signalLength 9 (2 ile 500 arası, tam sayı) | 80 | hayır |
| `granvilleRules` | Granville's Eight Rules | averagePeriod 20 (2 ile 500 arası, tam sayı) | 21 | hayır |
| `hiddenRsiDivergence` | Hidden RSI Divergence | rsiPeriod 14 (2 ile 500 arası, tam sayı); swingSide 5 (1 ile 500 arası, tam sayı); trendLength 20 (2 ile 500 arası, tam sayı) | 60 | hayır |
| `holyGrailSetup` | Holy Grail Setup | adxPeriod 14 (2 ile 500 arası, tam sayı); averagePeriod 20 (2 ile 500 arası, tam sayı); adxLevel 30 (1 ile 100 arası) | 60 | hayır |
| `insideDayNarrowRange4` | Inside Day and Narrow Range 4 | yok | 4 | hayır |
| `kaseDevstop` | Kase DevStop | window 20 (2 ile 500 arası, tam sayı); multiple 1 (0.1 ile 10 arası) | 21 | hayır |
| `macdDivergence` | MACD Divergence | sideCount 5 (1 ile 500 arası, tam sayı); windowSize 150 (1 ile 500 arası, tam sayı) | 80 | hayır |
| `narrowRange4` | Narrow Range 4 | yok | 4 | hayır |
| `narrowRange7` | Narrow Range 7 | yok | 7 | hayır |
| `openingRangeBreakout` | Opening Range Breakout | yok | 2 | hayır |
| `pocketPivot` | Pocket Pivot | lookback 10 (1 ile 500 arası, tam sayı); closeBand 1.05 (0.1 ile 10 arası) | 12 | evet |
| `rBreaker` | R-Breaker | breakShare 0.25 (0.1 ile 10 arası); reverseWeight 1.07 (0.1 ile 10 arası); reverseShare 0.07 (0.01 ile 10 arası) | 2 | hayır |
| `rsi2Strategy` | RSI 2 Strategy | rsiPeriod 2 (2 ile 500 arası, tam sayı); trendLength 200 (2 ile 500 arası, tam sayı); threshold 10 (1 ile 50 arası) | 200 | hayır |
| `rsiDivergence` | RSI Divergence | strengthPeriod 14 (2 ile 500 arası, tam sayı); sideCount 5 (1 ile 50 arası, tam sayı); windowSize 150 (10 ile 500 arası, tam sayı) | 60 | hayır |
| `safezoneStop` | SafeZone Stop | penetrationLength 10 (2 ile 500 arası, tam sayı); multiplier 2 (0.1 ile 10 arası) | 11 | hayır |
| `tdSequential` | TD Sequential | lag 4 (1 ile 50 arası, tam sayı) | 5 | hayır |
| `trendlineBreakout` | Trendline Breakout | sideCount 5 (1 ile 50 arası, tam sayı); lookBack 150 (10 ile 500 arası, tam sayı) | 11 | hayır |
| `tripleScreenTradingSystem` | Triple Screen Trading System | stochasticPeriod 14 (2 ile 500 arası, tam sayı) | 240 | hayır |
| `turtleSoup` | Turtle Soup | channelLength 20 (2 ile 500 arası, tam sayı); lookBack 60 (1 ile 500 arası, tam sayı) | 24 | hayır |
| `volatilityBreakout` | Volatility Breakout | rangeShare 0.5 (0.1 ile 10 arası) | 2 | hayır |
| `weinsteinStageAnalysis` | Weinstein Stage Analysis | averagePeriod 69 (2 ile 500 arası, tam sayı); slopeLag 3 (1 ile 50 arası, tam sayı); flatBand 0.005 (0.0001 ile 0.1 arası) | 72 | hayır |
| `wideRange7` | Wide Range 7 | length 7 (2 ile 500 arası, tam sayı) | 7 | hayır |
| `wilderReactionTrendSystem` | Wilder Reaction Trend System | yok | 2 | hayır |
| `wilderVolatilitySystem` | Wilder Volatility System | averagePeriod 7 (2 ile 500 arası, tam sayı); factor 3 (0.1 ile 10 arası) | 20 | hayır |
| `williamsFractals` | Williams Fractals | sideCount 2 (1 ile 50 arası, tam sayı) | 5 | hayır |
