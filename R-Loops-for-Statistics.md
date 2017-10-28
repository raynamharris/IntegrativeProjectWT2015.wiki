Welcome to the IntegrativeProjectWT2015 wiki!

    # load mtcars data
    data(mtcars)
    head(mtcars)

    ##                    mpg cyl disp  hp drat    wt  qsec vs am gear carb
    ## Mazda RX4         21.0   6  160 110 3.90 2.620 16.46  0  1    4    4
    ## Mazda RX4 Wag     21.0   6  160 110 3.90 2.875 17.02  0  1    4    4
    ## Datsun 710        22.8   4  108  93 3.85 2.320 18.61  1  1    4    1
    ## Hornet 4 Drive    21.4   6  258 110 3.08 3.215 19.44  1  0    3    1
    ## Hornet Sportabout 18.7   8  360 175 3.15 3.440 17.02  0  0    3    2
    ## Valiant           18.1   6  225 105 2.76 3.460 20.22  1  0    3    1

    # subset explainatory and response variables
    cyl <- mtcars[,c(2)]
    vars <- mtcars[,c(1,3:11)]

    # anova comparing effect of cycle on all other variables
    for(y in names(vars)){
      ymod<- summary(aov(vars[[y]] ~ cyl ))
      cat(paste('\nDependent var:', y, '\n'))
      print(ymod)
    }

    ## 
    ## Dependent var: mpg 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1  817.7   817.7   79.56 6.11e-10 ***
    ## Residuals   30  308.3    10.3                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: disp 
    ##             Df Sum Sq Mean Sq F value  Pr(>F)    
    ## cyl          1 387454  387454     131 1.8e-12 ***
    ## Residuals   30  88731    2958                    
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: hp 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1 100984  100984   67.71 3.48e-09 ***
    ## Residuals   30  44743    1491                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: drat 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1  4.342   4.342   28.81 8.24e-06 ***
    ## Residuals   30  4.521   0.151                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: wt 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1  18.17  18.172   47.38 1.22e-07 ***
    ## Residuals   30  11.51   0.384                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: qsec 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1  34.60   34.60   16.12 0.000366 ***
    ## Residuals   30  64.39    2.15                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: vs 
    ##             Df Sum Sq Mean Sq F value   Pr(>F)    
    ## cyl          1  5.177   5.177   57.57 1.84e-08 ***
    ## Residuals   30  2.698   0.090                     
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: am 
    ##             Df Sum Sq Mean Sq F value  Pr(>F)   
    ## cyl          1  2.108   2.108   11.27 0.00215 **
    ## Residuals   30  5.611   0.187                   
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: gear 
    ##             Df Sum Sq Mean Sq F value  Pr(>F)   
    ## cyl          1  4.096   4.096   9.617 0.00417 **
    ## Residuals   30 12.779   0.426                   
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1
    ## 
    ## Dependent var: carb 
    ##             Df Sum Sq Mean Sq F value  Pr(>F)   
    ## cyl          1  22.46  22.460   11.54 0.00194 **
    ## Residuals   30  58.41   1.947                   
    ## ---
    ## Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    # t.test comparing all variable between just 4 and 6 cycle cars
    mtcars <- mtcars[mtcars$cyl != "8",] 
    cyl <- mtcars[,c(2)]
    vars <- mtcars[,c(1,3:11)]


    for(y in names(vars)){
      ymod <- t.test(vars[[y]] ~ cyl )
      cat(paste('\nDependent var:', y, '\n'))
      print(ymod)
    }

    ## 
    ## Dependent var: mpg 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 4.7191, df = 12.956, p-value = 0.0004048
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##   3.751376 10.090182
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        26.66364        19.74286 
    ## 
    ## 
    ## Dependent var: disp 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = -4.423, df = 9.225, p-value = 0.001567
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -118.01437  -38.34147
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        105.1364        183.3143 
    ## 
    ## 
    ## Dependent var: hp 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = -3.5617, df = 11.486, p-value = 0.004176
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -64.02500 -15.27371
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        82.63636       122.28571 
    ## 
    ## 
    ## Dependent var: drat 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 2.2996, df = 10.462, p-value = 0.0432
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  0.01786978 0.95251983
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        4.070909        3.585714 
    ## 
    ## 
    ## Dependent var: wt 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = -3.8095, df = 15.998, p-value = 0.001542
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -1.2940827 -0.3687485
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        2.285727        3.117143 
    ## 
    ## 
    ## Dependent var: qsec 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 1.4136, df = 12.781, p-value = 0.1814
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.6159443  2.9362040
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        19.13727        17.97714 
    ## 
    ## 
    ## Dependent var: vs 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 1.5241, df = 8.4675, p-value = 0.1639
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.1683463  0.8436710
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##       0.9090909       0.5714286 
    ## 
    ## 
    ## Dependent var: am 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 1.2129, df = 11.604, p-value = 0.2493
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.2399217  0.8373243
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##       0.7272727       0.4285714 
    ## 
    ## 
    ## Dependent var: gear 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = 0.76055, df = 10.61, p-value = 0.4635
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -0.4457882  0.9133207
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        4.090909        3.857143 
    ## 
    ## 
    ## Dependent var: carb 
    ## 
    ##  Welch Two Sample t-test
    ## 
    ## data:  vars[[y]] by cyl
    ## t = -2.6788, df = 6.6395, p-value = 0.0332
    ## alternative hypothesis: true difference in means is not equal to 0
    ## 95 percent confidence interval:
    ##  -3.5638750 -0.2023588
    ## sample estimates:
    ## mean in group 4 mean in group 6 
    ##        1.545455        3.428571
