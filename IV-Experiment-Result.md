#### GPU Based Methods
Instance | CUDA-Cut | Fast-Cut | JF-Cut | Speedup
------------ | ------------- | ------------- | ------------- | -------------
Name | Accuracy &nbsp;&nbsp;Time(ms) | Time(ms) | Time(ms) | -/CUDA -/Fast
flower | 0.736&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48.6 | 9.7 | 4.2 | 11.5&nbsp;&nbsp;&nbsp;2.3
4 x 4 | 0.673&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;622.2 | 262.4 | 90.0 | 6.9&nbsp;&nbsp;&nbsp;2.9
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 9636.7 | 2192.3 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.4
person | 0.358&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;73.9 | 20.9 | 10.0 | 7.4&nbsp;&nbsp;&nbsp;2.1
4 x 4 | 0.674&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;612.0 | 290.9 | 120.7 | 5.1&nbsp;&nbsp;&nbsp;2.4
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 12131.0 | 3403.6 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.6
sponge | 1.000&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;48.7 | 5.4 | 4.4 | 11.0&nbsp;&nbsp;&nbsp;1.2
4 x 4 | 0.973&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;637.3 | 151.7 | 31.4 | 20.3&nbsp;&nbsp;&nbsp;4.8
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 3689.5 | 595.3 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.2
bone | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 5643.6 | 616.9 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.1
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 68712.3 | 6749.9 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.2
liver | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 6211.4 | 585.7 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.6
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 165704.3 | 16441.2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.1
babyface | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 7932.5 | 830.2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.6
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 104277.6 | 11309.2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.2
adhead | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 17084.4 | 1654.6 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;10.3
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 115991.0 | 10511.7 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;11.0
madagascar | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 49559.9 | 24465.4 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.0
lta | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 95605.9 | 51279.0 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.9
timescapes | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 357.2 | 78.6 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.5
the croods | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 9410.7 | 1374.6 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6.8
life of pi | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 743.4 | 80.9 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.2
mrbrain | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 9381.0 | 1226.2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7.7
lobster | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;- | 2892.9 | 321.5 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;9.0
The first Table shows the performance of CUDA-Cut, Fast-Cut and our method with millisecond precision.

#### Convergence Speed
Instance | Iterations | Ratios
------------ | ------------- | -------------
Name | CUDA Fast-Cut JF-Cut | -/CUDA -/Fast
flower | 155&nbsp;&nbsp;&nbsp;41&nbsp;&nbsp;&nbsp;10 | 15.5&nbsp;&nbsp;&nbsp;4.1
4 x 4 | 232&nbsp;&nbsp;&nbsp;174&nbsp;&nbsp;&nbsp;81 | 2.9&nbsp;&nbsp;&nbsp;2.1
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;516&nbsp;&nbsp;&nbsp;195 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6
person | 232&nbsp;&nbsp;&nbsp;100&nbsp;&nbsp;&nbsp;26 | 8.9&nbsp;&nbsp;&nbsp;3.8
4 x 4 | 232&nbsp;&nbsp;&nbsp;203&nbsp;&nbsp;&nbsp;88 | 2.6&nbsp;&nbsp;&nbsp;2.3
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;692&nbsp;&nbsp;&nbsp;366 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.9
sponge | 155&nbsp;&nbsp;&nbsp;31&nbsp;&nbsp;&nbsp;14 | 11.1&nbsp;&nbsp;&nbsp;2.2
4 x 4 | 232&nbsp;&nbsp;&nbsp;114&nbsp;&nbsp;&nbsp;27 | 8.6&nbsp;&nbsp;&nbsp;4.2
16 x 16 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;234&nbsp;&nbsp;&nbsp;84 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.8
bone | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;265&nbsp;&nbsp;&nbsp;125 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;410&nbsp;&nbsp;&nbsp;184 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2
liver | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;498&nbsp;&nbsp;&nbsp;170 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.9
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1721&nbsp;&nbsp;&nbsp;697 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5
babyface | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;512&nbsp;&nbsp;&nbsp;194 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;876&nbsp;&nbsp;&nbsp;413 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1
adhead | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;518&nbsp;&nbsp;&nbsp;197 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.6
2 x 2 x 2 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;439&nbsp;&nbsp;&nbsp;175 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5
madagascar | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1344&nbsp;&nbsp;&nbsp;609 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2
lta | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1344&nbsp;&nbsp;&nbsp;668 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.0
timescapes | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;36&nbsp;&nbsp;&nbsp;13 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.8
the croods | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;68&nbsp;&nbsp;&nbsp;34 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.0
life of pi | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;32&nbsp;&nbsp;&nbsp;10 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2
mrbrain | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;516&nbsp;&nbsp;&nbsp;282 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.8
lobster | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;214&nbsp;&nbsp;&nbsp;104 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1
The second table shows the convergence speed of different methods.

#### CPU Based Methods
Instance | BK | Grid-Cut | JF-Cut
------------ | ------------- | ------------- | -------------
Name | Total | 1 Core 8 Cores | Total -/BK -/GC-1 -/GC-8
flower | 29 | 18&nbsp;&nbsp;&nbsp;6 | 6&nbsp;&nbsp;&nbsp;4.7&nbsp;&nbsp;&nbsp;2.9&nbsp;&nbsp;&nbsp;1.0
4 x 4 | 495 | 131&nbsp;&nbsp;&nbsp;89 | 101&nbsp;&nbsp;&nbsp;4.9&nbsp;&nbsp;&nbsp;1.3&nbsp;&nbsp;&nbsp;0.9
16 x 16 | 9850 | 2392&nbsp;&nbsp;&nbsp;1462 | 1575&nbsp;&nbsp;&nbsp;6.3&nbsp;&nbsp;&nbsp;1.5&nbsp;&nbsp;&nbsp;0.9
person | 29 | 9&nbsp;&nbsp;&nbsp;7 | 14&nbsp;&nbsp;&nbsp;2.1&nbsp;&nbsp;&nbsp;0.6&nbsp;&nbsp;&nbsp;0.5
4 x 4 | 494 | 121&nbsp;&nbsp;&nbsp;92 | 118&nbsp;&nbsp;&nbsp;4.2&nbsp;&nbsp;&nbsp;1.0&nbsp;&nbsp;&nbsp;0.8
16 x 16 | 9111 | 2069&nbsp;&nbsp;&nbsp;1377 | 2417&nbsp;&nbsp;&nbsp;3.8&nbsp;&nbsp;&nbsp;0.9&nbsp;&nbsp;&nbsp;0.6
sponge | 28 | 7&nbsp;&nbsp;&nbsp;6 | 13&nbsp;&nbsp;&nbsp;2.2&nbsp;&nbsp;&nbsp;0.6&nbsp;&nbsp;&nbsp;0.5
4 x 4 | 466 | 93&nbsp;&nbsp;&nbsp;79 | 41&nbsp;&nbsp;&nbsp;11.5&nbsp;&nbsp;&nbsp;2.3&nbsp;&nbsp;&nbsp;1.9
16 x 16 | 7537 | 1531&nbsp;&nbsp;&nbsp;1265 | 595&nbsp;&nbsp;&nbsp;12.7&nbsp;&nbsp;&nbsp;2.6&nbsp;&nbsp;&nbsp;2.1
bone | 5761 | 867&nbsp;&nbsp;&nbsp;519 | 421&nbsp;&nbsp;&nbsp;13.7&nbsp;&nbsp;&nbsp;2.1&nbsp;&nbsp;&nbsp;1.2
2 x 2 x 2 | 204874 | 32057&nbsp;&nbsp;&nbsp;20402 | 4707&nbsp;&nbsp;&nbsp;43.5&nbsp;&nbsp;&nbsp;6.8&nbsp;&nbsp;&nbsp;4.3
liver | 10769 | 3254&nbsp;&nbsp;&nbsp;3916 | 305&nbsp;&nbsp;&nbsp;35.3&nbsp;&nbsp;&nbsp;10.7&nbsp;&nbsp;&nbsp;12.8
2 x 2 x 2 | 855279 | 237593&nbsp;&nbsp;&nbsp;256249 | 7923&nbsp;&nbsp;&nbsp;107.9&nbsp;&nbsp;&nbsp;30.0&nbsp;&nbsp;&nbsp;32.3
babyface | 8940 | 2619&nbsp;&nbsp;&nbsp;1501 | 459&nbsp;&nbsp;&nbsp;19.5&nbsp;&nbsp;&nbsp;5.7&nbsp;&nbsp;&nbsp;3.3
2 x 2 x 2 | 809026 | 231592&nbsp;&nbsp;&nbsp;233656 | 5825&nbsp;&nbsp;&nbsp;138.9&nbsp;&nbsp;&nbsp;39.8&nbsp;&nbsp;&nbsp;40.1
adhead | 23192 | 6517&nbsp;&nbsp;&nbsp;4149 | 980&nbsp;&nbsp;&nbsp;23.7&nbsp;&nbsp;&nbsp;6.6&nbsp;&nbsp;&nbsp;4.2
2 x 2 x 2 | 223934 | 41414&nbsp;&nbsp;&nbsp;21274 | 7921&nbsp;&nbsp;&nbsp;28.3&nbsp;&nbsp;&nbsp;5.2&nbsp;&nbsp;&nbsp;2.7
madagascar | 114673 | 29658&nbsp;&nbsp;&nbsp;12269 | 13730&nbsp;&nbsp;&nbsp;8.4&nbsp;&nbsp;&nbsp;2.2&nbsp;&nbsp;&nbsp;0.9
lta | 104006 | 32055&nbsp;&nbsp;&nbsp;13139 | 24275&nbsp;&nbsp;&nbsp;4.3&nbsp;&nbsp;&nbsp;1.3&nbsp;&nbsp;&nbsp;0.5
timescapes | 18175 | 3640&nbsp;&nbsp;&nbsp;2741 | -&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;-
the croods | 12603 | 2883&nbsp;&nbsp;&nbsp;2115 | 906&nbsp;&nbsp;&nbsp;13.9&nbsp;&nbsp;&nbsp;3.2&nbsp;&nbsp;&nbsp;2.3
life of pi | 11700 | 3925&nbsp;&nbsp;&nbsp;2162 | 209&nbsp;&nbsp;&nbsp;55.9&nbsp;&nbsp;&nbsp;18.8&nbsp;&nbsp;&nbsp;10.3
mrbrain | 3902 | 599&nbsp;&nbsp;&nbsp;597 | 798&nbsp;&nbsp;&nbsp;4.9&nbsp;&nbsp;&nbsp;0.8&nbsp;&nbsp;&nbsp;0.7
lobster | 7028 | 1428&nbsp;&nbsp;&nbsp; 657 | 229&nbsp;&nbsp;&nbsp;30.7&nbsp;&nbsp;&nbsp;6.2&nbsp;&nbsp;&nbsp;2.9
The third table shows the performance  of BK, Grid-Cut and our method.