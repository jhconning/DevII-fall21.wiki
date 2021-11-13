**Revisiting Misallocation   Endogineity issue in measuring the total Factor productivity**

Since github is giving me a hard time including equations, the equation included version is in the pdf file that I attach. 

Short proposal

![](https://www.dropbox.com/s/rr63grudmo7yuac/github%201.JPG?dl=0)

PDF version
[https://drive.google.com/file/d/1erYdpP7N2vXoAyvsDTNJkbmH4qJ7lMdc/view?usp=sharing](https://drive.google.com/file/d/1erYdpP7N2vXoAyvsDTNJkbmH4qJ7lMdc/view?usp=sharing)

1. Object of the project

This project aims to see if using econometric and machine learning methods to estimate the physical productivity in the firm level can give a better measure of misallocation. The project will be following the key paper Hsieh and Klenow (2009) in many ways but will try to change the estimation techniques for the physical productivity. 

2. Original paper and what to extend

The original paper Hsieh and Klenow (2009) does not incorporate estimation but rather obtains the physical productivity using calibration from a structural model that assumes monopolistic competition with heterogeneous firms. The firms produce differentiated products that will be aggregated with a CES aggregation function to produce an industry level output. The final output is a Cobb-Douglas production function of the industry level outputs. Single firm produces according to a firm level Cobb-Douglas production function. 




By solving the model, the key equation that measures the effect of misallocation on the total factor productivity is

<img src="https://render.githubusercontent.com/render/math?math=TFP_s= \left [  \sum_{i=1}^{M_s} ( A_{si} \cdot \frac{\overline{TFPR_s}}{ TFPR_{si} })^{\sigma-1}  \right ] ^{\frac{1}{\sigma-1}}">



One thing that Vollrath (2014) points out about the total factor productivity is that it is a monotonically increasing concave function of all the elements if <img src="https://render.githubusercontent.com/render/math?math=\frac{1}{\sigma-1}"> is less than 1. Therefore, if there is more dispersion in <img src="https://render.githubusercontent.com/render/math?math=$A_{si}$">, it will lower the total factor productivity. Thus, estimating the correct <img src="https://render.githubusercontent.com/render/math?math=$A_{si}$"> is important in measuring the effect of misallocation on the total factor productivity and eventually output. 

Hsieh and Klenow (2009) proposes the following calibration method to obtain <img src="https://render.githubusercontent.com/render/math?math=$A_{si}$"> following the model. 


<img src="https://render.githubusercontent.com/render/math?math= $A_{si}= \kappa_s \frac{(P_{si}Y_{si})^{\frac{\sigma}{\sigma-1}}} {K_{si}^{\alpha_s} L_{si}^{1-\alpha_s}}$">



where <img src="https://render.githubusercontent.com/render/math?math=$\kappa_s=(P_sY_s)^{-\frac{1}{\sigma-1}}/Ps$">

As mentioned in Vollrath (2014), the $TFP_s$ and $A_{si}$ are like Solow residuals. Thus, it might be able to estimate the model with regression. This project begins with this idea. In literature, there are attempts to get the residual productivity through econometric technique. 
Following Ackerberg, Vabes and Frazer (2015), consider a simple Cobb-Douglas production function in logs,

<img src="https://render.githubusercontent.com/render/math?math=y_{it}=\beta_0 \+ \beta_k k_{si} \+ \beta_l l_{it} \+ e_{it}">


where $y_{it}$ is the log of output, $k_{it}$ is the log of capital input and $l_{it}$ is the log of labour input. The productivity can be thought of as the residual of equation (4). However, the problem is that,

\begin{equation}
    e_{it}=\omega_{it}+\epsilon_{it},
\end{equation}

where $\omega_{it}$ represents productivity shocks that are potentially observed or predictable by firms when they make input decisions such as managerial ability of a firm. This part of the residual causes the endogeneity problem since if there is a productivity shock that is only unobservable to the economists, this shock will affect the input decision and will make the coefficient of OLS inconsistent and biased. Meanwhile, $\epsilon_{it}$ represents productivity shocks that are not observed. 

In Hsieh and Klenow (2009), this endogeneity problem might not be important since the Solow residual captures all the productivity shock that are not explained by input combination. This might be true for the industry level tfp but for the firm level tfp, estimating the correct productivity for each firm seems important since it affects the measurement of misallocation. 

For example, say there is a managerial skill that is important in deciding the input level $K_{si}$ and $L_{si}$. If high management skill somehow increases the input levels consistently (maybe the firm with low level management skill underpredicts the optimal level of inputs), it would give a high firm level tfp systematically if we follow equation (3) since the scaled revenue growth is raised to the power. It seems that equation (3) is working well in capturing the managerial skill. However, it might be the case that higher managerial skill can raise capital level while decrease labor level. Then, we have no information if this measure of tfp is correctly accounting for the higher managerial skill. Therefore, this project tries to gain a consistent estimate of tfp by solving this endogeneity problem with econometric tools and machine learning. 

3. Method to be used for extension

3.1 Econometric modification

First, this project tries to estimate the firm level productivity using the econometric method presented in \textcite{AVF2015}. AVF, for abbreviation, is a modification of two papers, Olley and Pakes (1996) and Levinshohn and Petrin (2003). 

In this short proposal, OP method will be shortly introduced. Among many other assumptions, the key assumption in OP is that,
\begin{equation}
    i_{it}=f_t(k_{it},\omega_{it}).
\end{equation}

Equation (6) states that investment is a function of the state variables $k_{it}$ and $\omega_{it}$. Further assumption sets $f_t(k_{it},\omega_{it})$ as strictly increasing in $\omega_{it}$. From this, we can write the productivity shock as an unknown function of observable, 

\begin{equation}
    \omega_{it}=f_t^{-1}(k_{it},i_{it}).
\end{equation}

Substitute this into the production function and get the GMM estimates $\hat{\beta_l}$ and $\widehat{\Phi}_t(k_{it},i_{it})$,
from 

\begin{equation}
    E[\epsilon_{it}|I_{it}]= E[y_{it}-\beta_l l_{it} - \Phi_t(k_{it},i_{it}) |I_{it}] =0
\end{equation}

The unknown function $\Phi_t(k_{it},i_{it})$ can be approximated with a polynomial function. This is the first stage of the estimation. We can further get consistent coefficients by doing a second stage OP estimation procedure. After getting the coefficients, the Hick's neutral tfp can be gained by the difference of the observed output and the predicted output. 

LP is similar but uses the demand function for an intermediate input rather than the investment demand equation. One advantage of using the intermediate input demand function is that it is not a dynamic problem such as investment. Ackerberg, Vabes and Frazer (2015) points out that even with all the adjustments and assumptions in OP and LP, there might be still an issue with functional dependence. The problem is that there might be functional dependencies between the inputs and investment or intermediate demand function, making the dependent variable coefficient unable to be estimated. To solve this problem AVF uses different assumptions and model specification. The key is that now the input demand function is conditional on $l_{it}$.

If I rearrange equation (3) and take logs,

\begin{equation}
    p_{si}y_{si}= \beta_0+ \gamma_s I_s + \beta_k k_{si} + \beta_l l_{it} + e_{it},
\end{equation}

where $I_s$ is an indicator variable for industry s. It tries to capture the industry specific $\kappa_s$ term. Equation (9) is similar to equation (4) and it is seems possible to use the AVF method to estimate $A_{si}$. One thing to mention is that there are papers such as Topalova and Khandewal (2011) that estimates tfp using LP method with directly using output level in India. It is curious if there are other data source in China and US that are similar to the data in Topalova and Khandewal (2011) and if the result of misallocation is somewhat different with Heish and Klenow (2009) using directly output levels.

3.2 Machine learning modification

Machine learning is now getting attention in approximating an unknown function to a certain degree when there is enough data. Since we have input data and the revenue data, we can approximate a prediction function for revenue given inputs. Then the residual can be thought of as the tfp. One machine learning technique that is popular for approximating the unknown function is Neural Networks. It is known by the universal approximation theorem that a continuous function can be approximated by any degree of error with a Neural Network. The advantage is that the inputs can have a highly non-linear relationship in producing the firm specific product. 

One direction currently under thought is using Neural Network to approximate the production function and then predict the value without the bias term, which is like an intercept in the linear regression model. Then, the idea is that the difference between the observed tfp and the predicted tfp is the Solow residual. The advantage of this model is that we are now not assuming any functional form for the firm level production function. 

Another direction is using Neural Network in the first stage of  Ackerberg, Vabes and Frazer (2015), which means getting the unknown function $\widetilde{\Phi_t}(k_{it},l_{it},m_{it})$ with neural network. AVF uses polynomial function to approximate this function. It is known by Stone–Weierstrass theorem that this approximation can be close if the function is continuous in a closed interval. However, Azinovic,Gaegauf and Scheidegger (2021) provides comparison between polynomial approximation and Neural Nets. One advantage is that Neural Net can resolve local features accurately while polynomial cannot, meaning that it might fail on kinked features. Thus, there might be gain of using Neural Network. 
