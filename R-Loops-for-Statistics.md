This Wiki describes a simple way to use a for loop to run statistics on a data frame with many response variables. I'll use the `mtcars` data for this example.

    data(mtcars)
    head(mtcars)

    ##                    mpg cyl disp  hp drat    wt  qsec vs am gear carb
    ## Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
    ## Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
    ## Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
    ## Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
    ## Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
    ## Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1

First, its useful to create two data frames that contain the explanatory
variables (`evars`) and response variable (`rvars`) for easy looping.

    evars <- mtcars[,c(2,10)]
    rvars <- mtcars[,c(1,3:9,11)]

Now, we can run an ANOVA comparing the effect of the number of cylinders
(cyl) and gears on the mean of all the response variables. We see, for
instance, that miles per gallon (mpg) differences according to cylinders
but not gears.

    for(y in names(rvars)){
      ymod <- summary(aov(rvars[[y]] ~ evars$cyl * evars$gear ))
      cat(paste('\nDependent var:', y, '\n'))
      print(ymod)
    }

    ## 
    ## Dependent var: mpg 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1  817.7   817.7  79.971 1.07e-09 ***
    ## evars$gear            1    5.4     5.4   0.531    0.472    
    ## evars$cyl:evars$gear  1   16.6    16.6   1.623    0.213    
    ## Residuals            28  286.3    10.2                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: disp 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1 387454  387454 135.560 3.03e-12 ***
    ## evars$gear            1   7769    7769   2.718    0.110    
    ## evars$cyl:evars$gear  1    933     933   0.326    0.572    
    ## Residuals            28  80029    2858                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: hp 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1 100984  100984 103.895  6.3e-11 ***
    ## evars$gear            1  15569   15569  16.017 0.000418 ***
    ## evars$cyl:evars$gear  1   1958    1958   2.015 0.166800    
    ## Residuals            28  27216     972                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: drat 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1  4.342   4.342  40.352 7.13e-07 ***
    ## evars$gear            1  1.473   1.473  13.689 0.000934 ***
    ## evars$cyl:evars$gear  1  0.035   0.035   0.324 0.573572    
    ## Residuals            28  3.013   0.108                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: wt 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1 18.172  18.172  51.017 8.99e-08 ***
    ## evars$gear            1  1.533   1.533   4.303   0.0473 *  
    ## evars$cyl:evars$gear  1  0.000   0.000   0.000   0.9908    
    ## Residuals            28  9.974   0.356                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: qsec 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1  34.60   34.60   32.60 4.01e-06 ***
    ## evars$gear            1  33.20   33.20   31.28 5.50e-06 ***
    ## evars$cyl:evars$gear  1   1.46    1.46    1.38     0.25    
    ## Residuals            28  29.72    1.06                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: vs 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1  5.177   5.177  75.981 1.82e-09 ***
    ## evars$gear            1  0.389   0.389   5.712   0.0238 *  
    ## evars$cyl:evars$gear  1  0.401   0.401   5.882   0.0220 *  
    ## Residuals            28  1.908   0.068                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: am 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1 2.1081  2.1081  22.064 6.35e-05 ***
    ## evars$gear            1 2.9347  2.9347  30.715 6.32e-06 ***
    ## evars$cyl:evars$gear  1 0.0006  0.0006   0.006    0.939    
    ## Residuals            28 2.6753  0.0955                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: carb 
    ##                      Df Sum Sq Mean Sq F value   Pr(>F)    
    ## evars$cyl             1  22.46  22.460  23.855 3.81e-05 ***
    ## evars$gear            1  30.42  30.422  32.311 4.29e-06 ***
    ## evars$cyl:evars$gear  1   1.63   1.630   1.731    0.199    
    ## Residuals            28  26.36   0.942                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

We can also subset the data first and then use a one-sided t-test to
compare the means of particular groups. Here, we use
`alternative = "less"` to test for a lower mean in the 4 cylinder group
compared to the 6 cylinder group. These results show that horsepower
(hp) are displacement (disp) are significantly higher in the 6 cylinder
group.

    mtcars <- mtcars[mtcars$cyl != "8",] 
    evars <- mtcars[,c(2,10)]
    rvars <- mtcars[,c(1,3:9,11)]

    for(y in names(rvars)){
      ymod <- t.test(rvars[[y]] ~ evars$cyl, alternative = "less" )
      cat(paste('\nDependent var:', y, '\n'))
      print(ymod)
    }

    ## 
    ## Dependent var: mpg 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = 4.7191, df = 12.956, p-value = 0.9998
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##      -Inf 9.518633
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        26.66364        19.74286 
    ## 
    ## 
    ## Dependent var: disp 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = -4.423, df = 9.225, p-value = 0.0007835
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##      -Inf -45.8666
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        105.1364        183.3143 
    ## 
    ## 
    ## Dependent var: hp 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = -3.5617, df = 11.486, p-value = 0.002088
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##       -Inf -19.73455
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        82.63636       122.28571 
    ## 
    ## 
    ## Dependent var: drat 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = 2.2996, df = 10.462, p-value = 0.9784
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##       -Inf 0.8659064
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        4.070909        3.585714 
    ## 
    ## 
    ## Dependent var: wt 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = -3.8095, df = 15.998, p-value = 0.0007709
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##        -Inf -0.4503794
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        2.285727        3.117143 
    ## 
    ## 
    ## Dependent var: qsec 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = 1.4136, df = 12.781, p-value = 0.9093
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##      -Inf 2.615415
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        19.13727        17.97714 
    ## 
    ## 
    ## Dependent var: vs 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = 1.5241, df = 8.4675, p-value = 0.918
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##       -Inf 0.7467009
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##       0.9090909       0.5714286 
    ## 
    ## 
    ## Dependent var: am 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = 1.2129, df = 11.604, p-value = 0.8754
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##      -Inf 0.738884
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##       0.7272727       0.4285714 
    ## 
    ## 
    ## Dependent var: carb 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  rvars[[y]] by evars$cyl
    ## t = -2.6788, df = 6.6395, p-value = 0.0166
    ## alternative hypothesis: true difference in means is less than 0
    ## 95 percent confidence interval:
    ##        -Inf -0.5403043
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        1.545455        3.428571